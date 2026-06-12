# Research: sources/linux/drivers/gpu/drm/ci/container.yml

## Purpose
This CI fragment customizes container package sets for DRM CI and disables inherited container jobs that the DRM pipeline does not use.

## Important APIs/Data Structures
- `.container` rewrites `CI_REPOSITORY_URL` and `CI_COMMIT_SHA` so ci-templates build from the pinned DRM CI project revision.
- `debian/x86_64_build-base`, `debian/arm64_build`, and test-gl jobs define `EXTRA_LOCAL_PACKAGES` for build and runtime containers.
- Numerous inherited container jobs are disabled with `rules: when: never`.

## Control Flow
Included container templates read these variables when building or reusing images. Only the package sets relevant to DRM kernel and IGT testing are retained; Android, Vulkan, video, Windows, Fedora, Alpine, and several architecture jobs are suppressed.

## Dependencies
It depends on freedesktop ci-templates and the top-level variables `DRM_CI_PROJECT_URL` and `DRM_CI_COMMIT_SHA`. Package names assume Debian trixie-style library naming such as `libdw1t64` and `libasound2t64`.

## Integration Points
`gitlab-ci.yml` includes this file, and `image-tags.yml` supplies the tags used by the container templates. Build and test jobs in `build.yml`, `kunit.yml`, and `test.yml` extend the resulting container jobs.

## Risks
Package lists can become stale as Debian package names change. Disabling inherited jobs is broad; new upstream dependencies may be missed if they expect one of those jobs. Pinning CI repository URL/SHA means container behavior follows the pinned Mesa/DRM CI revision, not necessarily local files.

## Test/Build Signals
Signals include container jobs using the expected package lists, absence of disabled inherited jobs in the pipeline, and successful build/test jobs that require packages listed here.
