# Research: sources/linux/drivers/video/fbdev/sh_mobile_lcdcfb.h

## Purpose
`sh_mobile_lcdcfb.h` provides the private cross-file declarations for the SH-Mobile LCDC fbdev driver. It defines per-channel register indexes, display entity callbacks, event identifiers, and the channel state object consumed by `sh_mobile_lcdcfb.c`.

## Important APIs/data structures
The `enum { LDDCKPAT1R, ... NR_CH_REGS }` assigns logical register indexes used by channel register offset arrays in the C file. `PALETTE_NR` fixes the pseudo-palette size at 16 entries. `struct sh_mobile_lcdc_entity_ops` contains `display_on()` and `display_off()` callbacks, while `struct sh_mobile_lcdc_entity` links an external display/transmitter module to an LCDC channel and default mode. `struct sh_mobile_lcdc_chan` is the main per-channel state: platform config, transmitter pointer, register offsets, open/use count lock, framebuffer DMA memory, pan offsets, frame-end/vsync synchronization, selected format and colorspace, geometry and pitch, backlight state, fbdev `fb_info`, pseudo-palette, display mode metadata, deferred I/O state, scatterlist, and blank status.

## Control flow
This header does not implement control flow. It shapes the control flow in the C file by giving probe/start/stop/fbdev callbacks a shared channel object and by defining the callback contract used when the LCDC enables or disables an attached display entity.

## Dependencies
The header depends on Linux completion, fbdev, mutex, and waitqueue types. It forward-declares backlight, fbdev, module, private LCDC, entity, and format structures to avoid pulling in the full implementation. It also relies on platform-data types such as `struct sh_mobile_lcdc_chan_cfg` being visible to the translation unit that includes both this header and `<video/sh_mobile_lcdc.h>`.

## Integration points
`sh_mobile_lcdcfb.c` includes this header directly and fills `struct sh_mobile_lcdc_chan` during platform probe. External transmitter drivers interact through `struct sh_mobile_lcdc_entity` and `struct sh_mobile_lcdc_entity_ops`, with status values `SH_MOBILE_LCDC_DISPLAY_CONNECTED` and `SH_MOBILE_LCDC_DISPLAY_DISCONNECTED`. The logical register enum integrates with the main and sub LCD offset arrays to keep register programming channel-agnostic.

## Risks
The channel structure is broad and mixes hardware state, fbdev state, synchronization, and resource ownership, so initialization and teardown order must stay aligned with the implementation. Register indexes in the enum are positional ABI for the C file's offset arrays; inserting or reordering entries without updating both arrays would corrupt MMIO programming. The entity callback contract is minimal and assumes callers handle module ownership and null callback checks correctly.

## Test/build signals
The primary build signal is successful compilation of `sh_mobile_lcdcfb.c` with this header and the platform data header. Runtime validation is indirect: correct channel register programming, successful transmitter display-on/off callbacks, working panning/vsync waits, and stable deferred I/O behavior all indicate the shared state definitions match their users.
