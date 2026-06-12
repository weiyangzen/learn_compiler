# Research: sources/linux/include/acpi/platform/aczephyr.h

## Purpose
Defines ACPICA host configuration for Zephyr targets, selecting a 64-bit, single-threaded, reduced-output environment with Zephyr system headers.

## Important APIs/Data Structures
Important macros include `ACPI_MACHINE_WIDTH`, `ACPI_NO_ERROR_MESSAGES`, `ACPI_USE_SYSTEM_CLIBRARY`, `ACPI_SINGLE_THREADED`, and `ACPI_USE_NATIVE_RSDP_POINTER`. It declares `acpi_enable_dbg_print(bool enable)`.

## Control Flow
There is no runtime flow in the header. Compile-time definitions configure ACPICA behavior, and included Zephyr headers provide kernel, device, filesystem, print, and assert facilities.

## Dependencies
Depends on Zephyr headers such as `zephyr/kernel.h`, `zephyr/device.h`, `zephyr/fs/fs.h`, `zephyr/sys/printk.h`, and `zephyr/sys/__assert.h`, plus C library headers.

## Integration Points
Used when ACPICA is built for Zephyr rather than Linux, binding ACPICA assumptions to Zephyr's kernel and debug-print environment.

## Risks
The forced 64-bit and single-threaded settings must match the target integration. Error-message suppression can make diagnostics harder unless debug print control is used deliberately.

## Test/Build Signals
Zephyr ACPICA builds validate include availability and machine-width assumptions. Runtime signal is controlled debug output via `acpi_enable_dbg_print()`.
