# Research: sources/linux/drivers/gpu/drm/ci/dtbs-check.sh

## Purpose
This script validates architecture DTBs against DRM display/GPU schemas through the kernel `dtbs_check` target.

## Important APIs/Data Structures
- `VENV_PATH`, `SCHEMA`, `KERNEL_ARCH`, and `FDO_CI_CONCURRENT` configure the validation environment.
- `dtbs-check.log` captures validation output.
- The make invocation uses `ARCH=${KERNEL_ARCH}` and `LLVM=1`.

## Control Flow
The script activates the dtschema venv, runs `make dtbs_check` for the selected architecture and schema filter, captures output, and exits 102 if the log has content. Empty logs produce normal success.

## Dependencies
It depends on LLVM tooling, dtschema, a configured kernel tree, and the architecture variables supplied by `check-devicetrees.yml` and `build.yml`.

## Integration Points
`dtbs-check:arm32` and `dtbs-check:arm64` run this script in the static-checks stage. The generated log is collected as a failure artifact.

## Risks
Validation scope is limited by `SCHEMA`, and exit code 102 is allowed in CI, so regressions require artifact inspection. Architecture mismatch in `KERNEL_ARCH` would validate the wrong DTB set or fail the build target.

## Test/Build Signals
Signals are empty `dtbs-check.log` for clean validation, printed log content and exit 102 for schema findings, and make failure output captured in the same log.
