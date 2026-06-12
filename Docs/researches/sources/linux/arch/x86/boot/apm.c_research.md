# Research: sources/linux/arch/x86/boot/apm.c

## Purpose
This file queries the BIOS for Advanced Power Management information during early x86 boot and stores the returned connection details in `boot_params`.

## Important APIs/Data Structures
- Public entry point: `int query_apm_bios(void)`.
- Uses `struct biosregs` for BIOS register input/output.
- Populates `boot_params.apm_bios_info` fields including code/data segments, offsets, lengths, version, and flags.

## Control Flow
- The function first performs the APM installation check through `int 0x15` with `AH=0x53`.
- It validates carry clear, the `"PM"` signature in `BX`, and 32-bit support in `CX`.
- It disconnects any prior interface, then performs a 32-bit connect.
- It copies returned segment and length information into `boot_params.apm_bios_info`.
- It re-runs the installation check over the 32-bit connection and either finalizes version/flags or disconnects and reports failure.

## Dependencies
- Depends on `boot.h` for `biosregs`, `boot_params`, `initregs()`, and `intcall()`.
- Relies entirely on BIOS interrupt `0x15` APM subfunctions.

## Integration Points
- `boot/Makefile` includes `apm.o` only when `CONFIG_X86_APM_BOOT` is enabled.
- The resulting APM metadata is passed forward in `boot_params` for later kernel consumption.

## Risks
- Firmware variance is the main risk; the file explicitly revalidates the connection because some BIOSes report inconsistent flags across calls.
- The code writes shared boot parameter state directly, so partial success/failure ordering matters.

## Test/Build Signals
- Presence of `apm.o` in the setup binary is gated by `CONFIG_X86_APM_BOOT`.
- Runtime confirmation comes from booting on BIOS systems with APM support and observing valid `boot_params.apm_bios_info` contents downstream.
