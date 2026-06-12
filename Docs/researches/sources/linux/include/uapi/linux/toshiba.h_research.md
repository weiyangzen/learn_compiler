# Research: sources/linux/include/uapi/linux/toshiba.h

## Purpose
This header defines the legacy userspace ABI for Toshiba laptop SMM and ACPI SCI access through procfs or device nodes.

## Important APIs/Data Structures
Path constants identify `TOSH_PROC`, `TOSH_DEVICE`, `TOSHIBA_ACPI_PROC`, and `TOSHIBA_ACPI_DEVICE`. `SMMRegisters` models the x86 register block passed to firmware calls, with packed fields after `eax`. Ioctls `TOSH_SMM` and `TOSHIBA_ACPI_SCI` use `_IOWR('t', ...)` with that register structure.

## Control Flow
Userspace opens the relevant Toshiba device and submits a populated `SMMRegisters` block. The kernel driver calls into SMM or ACPI SCI and returns modified register values to userspace.

## Dependencies
The header relies on ioctl macro definitions being available from surrounding kernel headers; it does not include them directly.

## Integration Points
It integrates platform-specific laptop utilities with Toshiba firmware interfaces and the `toshiba` or `toshiba_acpi` drivers.

## Risks
Firmware calls are model-specific and can fail or have side effects. ABI packing matters because register offsets are visible to ioctl callers.

## Test/Build Signals
Compilation should confirm ioctl constants and `SMMRegisters` layout. Runtime testing requires compatible hardware and validates expected register returns for safe SCI get/set commands.
