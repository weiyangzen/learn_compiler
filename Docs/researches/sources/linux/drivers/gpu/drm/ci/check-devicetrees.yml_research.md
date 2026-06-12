# Research: sources/linux/drivers/gpu/drm/ci/check-devicetrees.yml

## Purpose
This CI fragment defines static device-tree validation jobs for DRM-related DTBs and bindings across arm32, arm64, and binding-only checks.

## Important APIs/Data Structures
- `.dt-check-base` sets stage, timeout, schema filter, venv path, package installation, script dispatch, failure artifacts, and allowed exit code 102.
- `dtbs-check:arm32` and `dtbs-check:arm64` extend architecture build jobs and run `dtbs-check.sh`.
- `dt-binding-check` extends the generic build job and runs `dt-binding-check.sh` on x86_64.
- `SCRIPT_NAME` and `ARTIFACT_FILE` select the invoked script and log artifact.

## Control Flow
Each job installs LLVM, Python venv tooling, `dtschema`, and `yamllint`, then runs `drivers/gpu/drm/ci/${SCRIPT_NAME}`. On failure, the matching log is exposed as an artifact; exit code 102 is marked allowed failure.

## Dependencies
It depends on GitLab job inheritance from `build.yml`, Debian build templates, LLVM version variables, Python venv/pip, and the two shell scripts in this CI directory.

## Integration Points
`gitlab-ci.yml` includes this file in the static-checks stage. The scripts it invokes use `SCHEMA`, `KERNEL_ARCH`, and build-system targets to validate bindings and DTBs.

## Risks
The schema filter is limited to `display:gpu`, so it deliberately does not validate every binding. Installing `dtschema` at job time introduces dependency drift. Allowing exit code 102 can hide known validation failures if readers do not inspect artifacts.

## Test/Build Signals
Signals are `dtbs-check.log` or `dt-binding-check.log` on failures, normal job success when logs are empty, and allowed-failure status when scripts return 102 due to captured validation output.
