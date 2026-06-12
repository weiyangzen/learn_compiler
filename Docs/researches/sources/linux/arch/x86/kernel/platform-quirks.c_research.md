# Research: sources/linux/arch/x86/kernel/platform-quirks.c

## Purpose
This file sets the early x86 notion of which legacy PC features exist on the current platform subtype, before later drivers assume PS/2, RTC, BIOS reservation, or PNPBIOS availability.

## Important APIs/Data Structures
The key API is `x86_early_init_platform_quirks()`. Query helpers `x86_pnpbios_disabled()` and `arch_pnpbios_disabled()` expose the resulting policy. The file mutates fields inside `x86_platform.legacy`.

## Control Flow
The function starts from PC-like defaults, then switches on `boot_params.hdr.hardware_subarch`. Xen disables PNPBIOS and RTC access; Intel MID and CE4100 also mark i8042 absent. A platform-specific `set_legacy_features` callback can then further adjust the derived defaults.

## Dependencies
It depends on the boot protocol’s `boot_params`, the shared `x86_platform` structure, and BIOS/PNP configuration code.

## Integration Points
Early boot setup and later legacy device registration read these flags. For example, RTC registration in `rtc.c` and low-memory BIOS reservations depend on this platform feature model.

## Risks
If the hardware subarch is misreported, the kernel can hide working legacy devices or touch non-existent firmware interfaces. Because this runs very early, later code mostly trusts its decisions.

## Test/Build Signals
The main signal is downstream behavior: absence or presence of PNPBIOS probing, RTC registration, and BIOS region reservation on the selected subarch.
