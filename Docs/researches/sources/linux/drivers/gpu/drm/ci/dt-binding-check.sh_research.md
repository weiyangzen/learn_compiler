# Research: sources/linux/drivers/gpu/drm/ci/dt-binding-check.sh

## Purpose
This script runs the kernel `dt_binding_check` target for DRM display/GPU schemas and reports schema validation output in a CI-friendly way.

## Important APIs/Data Structures
- `VENV_PATH` points to the Python virtual environment, defaulting to `/tmp/dtschema-venv`.
- `SCHEMA` limits the make target to a schema subset.
- `FDO_CI_CONCURRENT` controls make parallelism.
- `dt-binding-check.log` captures both stdout and stderr from the make target.

## Control Flow
The script activates the venv, runs `make dt_binding_check` with `DT_SCHEMA_FILES=${SCHEMA}`, and writes output to the log. If the log is non-empty, it prints the log and exits 102; an empty log is treated as success.

## Dependencies
It depends on the kernel build system, dtschema installed in the venv by `check-devicetrees.yml`, and shell options `set -euxo pipefail` for strict failure behavior.

## Integration Points
`check-devicetrees.yml` invokes this script for the `dt-binding-check` job and treats exit code 102 as an allowed failure while preserving `dt-binding-check.log`.

## Risks
Any validation output, even if make returns success, becomes exit 102. The schema filter can miss issues outside `display:gpu`. The script assumes the venv exists and is already populated.

## Test/Build Signals
Signals are an empty `dt-binding-check.log` for success, printed validation output for failures, and exit code 102 when schema output is present.
