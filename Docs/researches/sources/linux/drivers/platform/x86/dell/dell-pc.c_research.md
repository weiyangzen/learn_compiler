# Research: sources/linux/drivers/platform/x86/dell/dell-pc.c

## Purpose
`dell-pc.c` exposes Dell thermal mode control through the generic `platform_profile` API for supported Dell systems regardless of form factor. It uses the Dell SMBIOS thermal-management command rather than laptop-specific hooks.

## Important APIs/Data Structures
`enum thermal_mode_bits` maps Dell USTT thermal bits to balanced, cool-bottom, quiet, and performance modes. `supported_modes` caches firmware-supported bits. The driver uses `struct platform_profile_ops` with probe/get/set callbacks and creates a `faux_device` named `dell-pc`.

## Control Flow
`dell_init()` checks DMI vendor strings and creates the faux device. `dell_pc_faux_probe()` checks that SMBIOS class `CLASS_INFO` is supported, reads supported thermal modes, and registers platform_profile. Profile get reads thermal information and maps the current Dell bit to a platform profile. Profile set preserves current AAC mode, then writes the desired thermal mode. Probe also re-applies the current mode to synchronize ACPI with USTT state.

## Dependencies
The driver depends on DMI, faux devices, platform_profile, bitfield helpers, and `dell-smbios.h`. It requires `DELL_SMBIOS` and `ACPI_PLATFORM_PROFILE` from Kconfig.

## Integration Points
The main integration is with `dell-smbios-base.c` through `dell_fill_request()`, `dell_send_request()`, and `dell_smbios_class_is_supported()`. Userspace sees the standard platform_profile interface for `dell-pc`.

## Risks
Firmware returns bitfields where only some modes may be valid; bad or unexpected bit combinations return errors. The driver assumes class support plus successful thermal query is sufficient to expose platform_profile. Thermal mode changes can affect acoustics and performance globally.

## Test/Build Signals
Build with `CONFIG_DELL_PC` and `CONFIG_DELL_SMBIOS`. Runtime tests should verify no-op on non-Dell DMI, graceful failure when SMBIOS class or thermal command is unsupported, correct advertised profile choices, and successful get/set round-trips for each supported mode.
