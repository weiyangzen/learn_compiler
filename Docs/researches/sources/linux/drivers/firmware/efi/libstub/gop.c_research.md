# Research: sources/linux/drivers/firmware/efi/libstub/gop.c

## Purpose

This file handles EFI Graphics Output Protocol discovery, optional mode selection from `video=efifb:*`, framebuffer metadata construction, and EDID capture for early console/sysfb handoff.

## Important APIs/Data Structures

- `efi_parse_option_graphics()` parses `mode=N`, `WxH[-rgb|-bgr|-depth]`, `auto`, and `list`.
- Mode helpers include `choose_mode_modenum()`, `choose_mode_res()`, `choose_mode_auto()`, and `choose_mode_list()`.
- `setup_screen_info()` fills Linux `struct screen_info` with framebuffer base, dimensions, line length, channel masks, and capabilities.
- `setup_edid_info()` copies active or discovered EDID into `struct edid_info`.
- `find_handle_with_primary_gop()` prefers GOP handles that also support ConOut.
- `efi_setup_graphics()` is the public setup entry.

## Control Flow

Command-line parsing stores a single requested graphics action. Setup locates all GOP handles, chooses the primary display by ConOut support or first usable GOP, optionally changes mode, fills screen information from the active mode, and tries active EDID before discovered EDID. The `list` mode prints all GOP modes and waits for a key or timeout before continuing.

## Dependencies

It depends on EFI GOP, EDID active/discovered protocols, console input for the list wait, `screen_info` ABI, bit helpers, numeric parsing from `string.c`, and stub logging/printing.

## Integration Points

x86 `boot_params`, common `sysfb_display_info`, and zboot primary-display tables use this output to provide efifb/sysfb early display. `efi_parse_options()` feeds this file through `video=efifb:` parsing. Firmware GOP handle quirks are handled by preferring ConOut devices to avoid console splitter pseudo-devices.

## Risks

Invalid pixel formats, BLT-only modes, and missing EDID are tolerated but can reduce display quality. Mode switching before ExitBootServices can upset firmware on some platforms. `list` mode blocks boot for up to ten seconds. Incorrect framebuffer mask calculation would break colors or line length in early graphics.

## Test/Build Signals

Build signals include EFI stub builds with graphics support. Runtime signals include successful early console/efifb output, correct `/proc/fb` dimensions, EDID availability when configured, and expected behavior for `video=efifb:list`, `auto`, explicit mode number, and resolution selectors.
