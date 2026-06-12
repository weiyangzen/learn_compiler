# Research: sources/linux/include/linux/screen_info.h

## Purpose
This header provides kernel helpers around the boot-time `struct screen_info` ABI. It decodes video type, linear framebuffer address and size, VESA/VBE quirks, framebuffer resources, pixel formats, and optional PCI ownership for early console and framebuffer handoff.

## Important APIs/Data Structures
The main data structure is `struct screen_info` from `uapi/linux/screen_info.h`. Helpers include `screen_info_video_type()`, `__screen_info_lfb_base()`, `__screen_info_set_lfb_base()`, `__screen_info_lfb_size()`, `__screen_info_vbe_mode_nonvga()`, and `__screen_info_vesapm_info_base()`. Exported declarations include `screen_info_resources()`, `__screen_info_lfb_bits_per_pixel()`, `screen_info_pixel_format()`, `screen_info_apply_fixups()`, and `screen_info_pci_dev()`. `SCREEN_INFO_MAX_RESOURCES` bounds the number of resources generated.

## Control Flow
Consumers inspect `screen_info` passed by firmware or boot code. `screen_info_video_type()` first checks that output is enabled, accepts known `VIDEO_TYPE_*` values, and otherwise infers legacy text-mode display type from mode, line/column, and EGA/VGA fields. Framebuffer helpers calculate base and size, accounting for 64-bit base capability and the VLFB size encoding.

## Dependencies
The header depends on the uapi screen-info layout and `linux/bits.h`. PCI-specific fixup and lookup helpers are enabled only under `CONFIG_PCI`; otherwise they compile to no-op and `NULL` stubs.

## Integration Points
This file integrates architecture boot data, early console setup, framebuffer drivers, simpledrm/efifb-style handoff, resource reservation, pixel-format conversion, and optional PCI device association.

## Risks
Legacy video fields are compact and firmware-provided, so invalid or stale boot data can reserve wrong memory or choose the wrong display path. The 64-bit framebuffer base depends on `VIDEO_CAPABILITY_64BIT_BASE`; failing to maintain the capability bit with `__screen_info_set_lfb_base()` can truncate addresses.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_PCI`. Runtime indicators are correct resource ranges from `screen_info_resources()`, expected pixel-format decoding, and absence of framebuffer overlap or VGA-resource misuse on non-VGA VBE modes.
