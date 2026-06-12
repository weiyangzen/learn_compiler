# Research: sources/linux/drivers/scsi/qedf/qedf_version.h

## Purpose

`qedf_version.h` centralizes the QEDF FCoE driver version constants. It gives the human-readable module version string and the numeric major, minor, revision, and engineering components passed into the QED slowpath during driver startup.

## Important APIs/Data Structures

- `QEDF_VERSION` is the module-visible version string, currently `8.42.3.0`.
- `QEDF_DRIVER_MAJOR_VER`, `QEDF_DRIVER_MINOR_VER`, `QEDF_DRIVER_REV_VER`, and `QEDF_DRIVER_ENG_VER` split the same version into integers.
- The file defines constants only; it has no structs, functions, or state.

## Control Flow

There is no executable control flow. Consumers include the header and compile the constants into module metadata and slowpath registration structures.

## Dependencies

The header has no includes and depends only on C preprocessor macro expansion. It is implicitly tied to `qedf_main.c`, where `MODULE_VERSION(QEDF_VERSION)` and `struct qed_slowpath_params` consume these values.

## Integration Points

- Kernel module metadata uses `QEDF_VERSION`.
- QED common slowpath startup receives the numeric driver version fields so management firmware can identify the protocol driver.
- Driver banner logging reports the same version string.

## Risks

- Version skew is easy if the string and numeric fields are not updated together.
- Because this file has no guard, repeated inclusion is only safe because it defines idempotent macros with the same values; changing it to include non-macro declarations would need a guard.

## Test/Build Signals

- A successful QEDF module build validates the macros are visible to including source.
- Runtime signals are module banner output and `modinfo` version metadata matching `8.42.3.0`.
