# Research: sources/linux/drivers/platform/x86/dell/dell-smbios.h

## Purpose
`dell-smbios.h` defines the shared Dell SMBIOS calling-interface contract for Dell platform drivers and backend implementations.

## Important APIs/Data Structures
The header defines command classes/selectors used by kernel drivers, kernel-handled token IDs for brightness, keyboard backlight, battery charge modes, and mute LEDs, plus packed DMI structures `struct calling_interface_token` and `struct calling_interface_structure`. It declares exported helper APIs for backend registration, call filtering, SMBIOS calls, request filling/sending, token lookup, laptop notifier chains, class support checks, and optional backend init/exit.

## Control Flow
Conditional sections provide real backend prototypes when `CONFIG_DELL_SMBIOS_WMI` or `CONFIG_DELL_SMBIOS_SMM` are enabled, otherwise inline stubs return `-ENODEV` or do nothing. Callers fill a `struct calling_interface_buffer`, set class/select directly or through `dell_send_request()`, and let the base dispatch to a backend.

## Dependencies
It includes generic device declarations and UAPI WMI definitions for `struct calling_interface_buffer` and related constants.

## Integration Points
Included by `dell-smbios-base.c`, WMI/SMM backends, `dell-laptop.c`, and `dell-pc.c`. The token constants mark firmware controls reserved for kernel drivers and are also used by the base filter to block unsafe userspace access.

## Risks
Changing token IDs, class constants, or packed DMI layout can break firmware interaction. Stub behavior means code must handle `-ENODEV` when optional backends are compiled out.

## Test/Build Signals
Compile all backend combinations to validate stubs and prototypes. Runtime behavior is validated through clients such as `dell-laptop` and `dell-pc` successfully locating tokens and sending requests.
