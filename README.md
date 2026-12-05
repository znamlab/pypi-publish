# Publish a Python package on GitHub release

The reusable build workflow builds a source distribution and wheel from the release commit. The release workflow calls it and uploads the distributions to PyPI using Trusted Publishing. PyPA recommends keeping the upload job in the calling workflow because Trusted Publishing in reusable workflows is currently unsupported. [Build workflow](.github/workflows/build-python-package.yml) · [Release workflow](examples/release.yml) · [PyPA documentation](https://github.com/pypa/gh-action-pypi-publish#non-goals)

1. Copy `examples/release.yml` to `.github/workflows/release.yml` in the package repository.
2. Copy `.github/workflows/build-python-package.yml` there too, or keep it in a shared repository and change the caller's `jobs.build.uses` to `OWNER/REPO/.github/workflows/build-python-package.yml@REF`. Use a commit SHA or release tag for `REF`. [GitHub reusable workflow documentation](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
3. Create a GitHub Actions environment named `pypi` in the package repository. On PyPI, register the package repository's owner and name, workflow filename `release.yml`, and environment `pypi`. For a first publication, add a pending publisher with the package name from your build metadata. [Existing project](https://docs.pypi.org/trusted-publishers/adding-a-publisher/) · [New project](https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/)
4. Include the workflow in the tagged commit and publish the GitHub release. Publishing a stable release or a prerelease starts the workflow. Set the Python package version in your project metadata or through your build backend's tag-based versioning. [GitHub release events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#release)

The build defaults to Python 3.14 and the caller's repository root. To override these defaults, add a `with` block under `jobs.build` in the release workflow.

```yaml
with:
  python-version: '3.13'
  package-directory: packages/my-package
```
