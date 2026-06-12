# Research: sources/linux/drivers/firmware/sysfb_simplefb.c

## Purpose
This file converts firmware `screen_info` into `simple-framebuffer` platform data and creates the corresponding platform device with a correctly bounded VRAM resource. It is the simplefb-specific half of generic system framebuffer registration.

## Important APIs and Data Structures
`sysfb_parse_mode()` fills `struct simplefb_platform_data` with format, width, height, and stride when the screen mode matches an entry in `SIMPLEFB_FORMATS`. `sysfb_create_simplefb()` builds the `simple-framebuffer` platform device, its `BOOTFB` memory resource, and platform data.

## Control Flow
Mode parsing only accepts VESA linear framebuffer and EFI framebuffer video types. It derives bits per pixel, rejects transparent formats, and matches RGB field sizes/offsets to a known simplefb format. Device creation assembles a 64-bit framebuffer base when the capability bit is set, validates address representability, computes the visible framebuffer length from height times stride, verifies that length fits within advertised VRAM, page-aligns it, registers the memory resource and mode data, then adds the platform device.

## Dependencies
The code depends on `screen_info` accessors, simplefb platform format definitions, `resource_size_t` representability, page alignment, and `sysfb_set_efifb_fwnode()`. It is called by `sysfb.c` during early framebuffer platform device setup.

## Integration Points
The output platform device is consumed by the simple-framebuffer driver. The resource name `BOOTFB`, device name `simple-framebuffer`, parent device, and EFI fwnode association connect firmware-discovered framebuffer memory to the Linux platform-device model.

## Risks
Framebuffer base truncation on systems where `resource_size_t` cannot represent the 64-bit address is rejected. `length = height * stride` is stored in `u32`, so callers rely on realistic firmware-provided mode sizes. Using visible framebuffer size instead of full VRAM avoids huge mappings, but an incorrect stride/height from firmware can reject otherwise usable framebuffers. Transparent formats are deliberately unsupported for VESA/EFI.

## Test and Build Signals
Build signals require `CONFIG_SYSFB_SIMPLEFB` consumers and simplefb platform data. Runtime tests should cover RGB field matching for common EFI/VESA modes, 64-bit base handling, zero/inaccessible base rejection, VRAM-smaller-than-visible warning, resource end overflow rejection, and successful bind by the simple-framebuffer driver.
