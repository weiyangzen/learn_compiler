# Research: sources/linux/drivers/gpu/ipu-v3/ipu-dc.c

## Purpose
This file controls the IPUv3 Display Controller (DC), which turns display DMA data into DI-synchronized output streams. It configures write-channel microcode templates, event links, bus-format maps, display widths, channel ownership, and DC module reference counting.

## Important APIs/Data Structures
- `struct ipu_dc` represents one DC channel with DI association, channel base, channel number, and in-use flag.
- `struct ipu_dc_priv` stores global DC/template MMIO bases, IPU/device pointers, ten channel objects, a mutex, completion, and use count.
- `enum ipu_dc_map` names programmed component maps for RGB24, RGB565, GBR24, BGR666, LVDS666, and BGR24.
- Exported APIs include `ipu_dc_init_sync()`, `ipu_dc_enable()`, `ipu_dc_enable_channel()`, `ipu_dc_disable_channel()`, `ipu_dc_disable()`, `ipu_dc_get()`, and `ipu_dc_put()`.

## Control Flow
`ipu_dc_init()` maps DC registers and template memory, initializes per-channel base offsets, writes default channel configuration for channels 1 and 5, sets global sync priority, stores private state in `ipu->dc_priv`, and programs all supported RGB component maps.

Clients acquire a channel with `ipu_dc_get()`. `ipu_dc_init_sync()` binds the channel to a DI, chooses the component map from the media-bus format, picks DI sync counter 5 for progressive mode or 6 for interlaced mode, reserves template words per DI, links events to template addresses, writes microcode words, clears unrelated events, sets field mode, writes channel address 0, and writes the display width. Module-level enable/disable uses a mutex-protected reference count around `IPU_CONF_DC_EN`.

## Dependencies
The file depends on Linux export/module/types/errno/delay/interrupt/I/O APIs, media-bus format constants, `<video/imx-ipu-v3.h>`, and `ipu-prv.h`. It calls `ipu_di_get_num()` and `ipu_module_enable()/disable()`.

## Integration Points
DC sits between IDMAC/DMFC display channels and DI timing output. `ipu-common.c` creates CRTC children using DC channel 5 for DI0 and DC channel 1 for DI1. Display setup must coordinate DI timing, DC sync microcode, DMFC FIFO configuration, DP blending/color conversion, and CPMEM channel descriptors.

## Risks
- `ipu_dc_init_sync()` warns but does not fail when active width is not 8-byte aligned.
- Unsupported bus formats fall through to RGB24 after a `WARN_ON(1)`, which can hide bad client input while producing wrong color wiring.
- Template word allocation is fixed at five words per DI; new microcode sequences must avoid overlap.
- Reference counts are clamped back to zero after underflow, which masks unbalanced disable calls.
- Several fields are hardware magic values and event priorities; small edits can break display scanout timing.

## Test/Build Signals
Runtime validation includes stable display output for DC channels 1 and 5, correct colors for all configured bus formats, working interlaced/progressive modes, no width-alignment warnings in normal modes, and balanced `ipu_dc_enable()`/`ipu_dc_disable()` calls. `imx-ipu-v3.o` compilation covers syntax and symbol integration.
