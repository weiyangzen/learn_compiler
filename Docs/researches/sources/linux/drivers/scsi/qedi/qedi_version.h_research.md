# Research: sources/linux/drivers/scsi/qedi/qedi_version.h

## Purpose

`qedi_version.h` centralizes the qedi driver version numbers used for module metadata and for reporting driver version components to QED firmware/common slowpath setup.

## Important APIs and Data Structures

- `QEDI_MODULE_VERSION` is the string module version, `"8.37.0.20"`.
- `QEDI_DRIVER_MAJOR_VER`, `QEDI_DRIVER_MINOR_VER`, `QEDI_DRIVER_REV_VER`, and `QEDI_DRIVER_ENG_VER` split the same version into numeric components.

## Control Flow

This header has no executable control flow. `qedi_main.c` includes it indirectly through qedi headers and uses the numeric values to populate `qed_slowpath_params`; it also uses `QEDI_MODULE_VERSION` in driver logging and `MODULE_VERSION()`.

## Dependencies

- No external includes are required by this header.
- Consumers must include it in a context where preprocessor macros can be used for module metadata and slowpath parameter fields.

## Integration Points

- Module metadata reports `QEDI_MODULE_VERSION`.
- Probe logging prints the qedi module version alongside firmware version numbers.
- QED slowpath start receives the numeric major, minor, revision, and engineering version values.

## Risks

- Version string and numeric components can drift if only one representation is updated.
- Firmware or management tooling may rely on these values for compatibility diagnostics, so incorrect numbers can make support/debugging harder.

## Test and Build Signals

- Compile-time usage should remain trivial; mismatched macro names would fail in `qedi_main.c`.
- Runtime signals are module metadata output, probe logs, and QED slowpath version reporting.
