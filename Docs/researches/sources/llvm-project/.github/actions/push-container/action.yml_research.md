# Research: sources/llvm-project/.github/actions/push-container/action.yml

## Purpose

This composite GitHub Action downloads container image tar artifacts from the current workflow job and pushes them to the GitHub Container Registry.

## Important APIs/Data Structures

It has one required input, `token`, used as `GITHUB_TOKEN` for `podman login`. The shell function `push_container(image_name)` tags a commit-addressed image as `latest`, pushes both names with zstd compression, and is reused for architecture-specific and default amd64 aliases.

## Control Flow

The action first downloads all artifacts with `actions/download-artifact` pinned by SHA. It logs in to `ghcr.io` as `github.actor`, finds all `*.tar` files, loads each with `podman load`, extracts the loaded image name, pushes the image and its `latest` tag, and for `/amd64/` image paths creates an additional alias with the architecture component removed before pushing that alias and latest alias.

## Dependencies

It depends on GitHub composite action support, Bash, Podman, `find`, `sed`, `dirname`, `basename`, `actions/download-artifact`, and GHCR authentication. It expects tar artifacts created by the build-container action.

## Integration Points

The action is the publish half of the repository's container workflow. It consumes artifacts from `.github/actions/build-container/action.yml` and follows the same architecture-aware naming convention. The amd64 alias keeps compatibility with registries or users expecting image names without an architecture path segment.

## Risks

The loop uses `for f in $(find ...)`, so artifact paths with whitespace would split incorrectly. The `latest` tag substitution assumes the image tag is hexadecimal; non-hex tags will not be converted to latest. `podman login -p` passes a token on the command line, which can be less desirable than stdin-based login even though GitHub masks secrets.

## Test/Build Signals

Signals are successful artifact download, `podman load` output containing `Loaded image: ...`, successful GHCR login, successful pushes for commit tags and latest tags, and additional alias pushes for amd64 images.
