# Research: sources/linux/include/uapi/misc/amd-apml.h

## Purpose
Defines ioctl message formats for AMD APML/SBRMI mailbox, CPUID, MCA MSR, and register-transfer commands.

## Important APIs/data structures
Exports message structs `apml_mbox_msg`, `apml_cpuid_msg`, `apml_mcamsr_msg`, and `apml_reg_xfer_msg`, base ioctl number `SB_BASE_IOCTL_NR`, and `SBRMI_IOCTL_*` commands using `_IOWR`.

## Control flow
User space fills a command-specific struct, issues the ioctl to an APML/SBRMI device, and reads status/output fields returned by firmware or management hardware.

## Dependencies
Includes `linux/types.h`; ioctl macros are expected from the broader UAPI include environment.

## Integration points
Used by platform monitoring/management tools, AMD server management drivers, and firmware mailbox paths.

## Risks
These commands touch low-level processor management state. Incorrect register or mailbox parameters can return misleading telemetry or affect platform behavior. Struct layout is ioctl ABI.

## Test/build signals
Signals include ioctl compile tests, safe mailbox query commands, CPUID reads, MCA MSR reads where supported, and error handling on unsupported hardware.
