# Research: sources/linux/drivers/firmware/sysfb.c

## Purpose
`sysfb.c` registers a platform device for the firmware-provided boot framebuffer described by global `screen_info`. It prefers a `simple-framebuffer` device when the mode is compatible and otherwise falls back to legacy framebuffer platform devices such as `efi-framebuffer`, `vesa-framebuffer`, `vga-framebuffer`, `ega-framebuffer`, or `platform-framebuffer`.

## Important APIs and Data Structures
The global static `pd` tracks the registered framebuffer platform device. `disable_lock` and `disabled` serialize registration against `sysfb_disable()`. Exported APIs are `sysfb_disable()` and `sysfb_handles_screen_info()`. Internal helpers include `sysfb_unregister()`, `sysfb_pci_dev_is_enabled()`, and `sysfb_parent_dev()`.

## Control Flow
`sysfb_init()` runs at device-init time. It applies screen-info fixups, checks the disabled flag, applies EFI quirks, resolves an optional PCI parent device, attempts `sysfb_parse_mode()` and `sysfb_create_simplefb()`, and falls back to allocating/adding a legacy platform device with display info as platform data. `sysfb_disable()` may unregister an existing device and prevent future registration when no device is specified or the supplied device matches the resolved parent.

## Dependencies
The file depends on `screen_info`, sysfb helper APIs declared in `linux/sysfb.h`, simplefb platform data, platform devices, optional PCI helpers, and EFI/sysfb quirk helpers supplied elsewhere. It calls into `sysfb_simplefb.c` when `CONFIG_SYSFB_SIMPLEFB` provides simplefb creation.

## Integration Points
Framebuffer and DRM drivers can call `sysfb_disable()` before taking over firmware framebuffer memory. `sysfb_handles_screen_info()` lets architecture or display code decide whether sysfb owns setup for the global screen info. The registered platform device is later bound by simplefb, efifb, vesafb, or other legacy framebuffer drivers.

## Risks
Parent-device reference handling is important because `sysfb_parent_dev()` can return PCI devices with a reference that `sysfb_init()` drops through `put_device()`. If the PCI memory command bit is disabled, registration is skipped with `-ENODEV`. Simplefb creation failures intentionally fall back to legacy devices, so changes must preserve fallback semantics. The single static `pd` assumes device ID 0 and one primary system framebuffer.

## Test and Build Signals
Build coverage should include both PCI and non-PCI configurations and with/without simplefb support. Runtime signals include a registered `simple-framebuffer` for compatible VESA/EFI modes, correct legacy fallback for incompatible modes, `sysfb_disable()` unregistering the platform device, and no registration when `screen_info_video_type()` is absent or the PCI parent is disabled.
