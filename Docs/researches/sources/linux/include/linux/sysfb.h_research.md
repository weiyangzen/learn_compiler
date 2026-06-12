# Research: sources/linux/include/linux/sysfb.h

## Purpose
This header defines generic system framebuffer support, especially for firmware-provided framebuffers on x86/EFI systems and simplefb platform-device creation.

## Important APIs/Data Structures
It defines Mac model quirk identifiers, `struct efifb_dmi_info`, `struct sysfb_display_info`, and the global `sysfb_primary_display`. APIs include `sysfb_disable()`, `sysfb_handles_screen_info()`, `sysfb_apply_efi_quirks()`, `sysfb_set_efifb_fwnode()`, `sysfb_parse_mode()`, and `sysfb_create_simplefb()`, with stubs when corresponding configs are disabled.

## Control Flow
Early framebuffer information is stored in `screen_info` and optional EDID. Sysfb code can apply EFI/DMI quirks, decide whether it handles screen info, parse a simplefb mode, and create a platform device for the firmware framebuffer. Drivers can call `sysfb_disable()` to prevent conflicting generic framebuffer devices.

## Dependencies
The header depends on `linux/err.h`, `linux/platform_data/simplefb.h`, `linux/screen_info.h`, `linux/types.h`, and `video/edid.h`.

## Integration Points
It integrates firmware framebuffer discovery, EFI quirks, DMI model handling, simplefb platform data, platform devices, and native graphics drivers that need to disable firmware framebuffers.

## Risks
Incorrect mode parsing or quirks can expose a broken framebuffer or conflict with native GPU drivers. Disabled simplefb support returns `ERR_PTR(-EINVAL)` for creation, so callers must check errors. EDID storage exists only with `CONFIG_FIRMWARE_EDID`.

## Test/Build Signals
Build signals include `CONFIG_SYSFB`, `CONFIG_EFI`, `CONFIG_SYSFB_SIMPLEFB`, and `CONFIG_FIRMWARE_EDID` combinations. Runtime signals include correct firmware framebuffer registration, native driver takeover without conflicts, EFI quirk application on affected machines, and simplefb mode matching visible output.
