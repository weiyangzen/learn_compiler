# Research: sources/linux/drivers/gpu/ipu-v3/ipu-di.c

## Purpose
This file configures IPUv3 Display Interface timing generators. It creates pixel clocks, sync waveforms, polarity settings, and videomode adjustments for DI0/DI1, and exposes acquisition and module enable/disable APIs used by display clients.

## Important APIs/Data Structures
- `struct ipu_di` stores MMIO base, id, module mask, DI/IPU/pixel clocks, in-use state, and parent IPU pointer.
- `struct di_sync_config` is a compact description of one DI waveform generator's run count/source, offsets, repeat count, clear sources, polarity triggers, and up/down counts.
- Local enums define DI pins and sync-wave source numbers.
- Exported APIs include `ipu_di_adjust_videomode()`, `ipu_di_init_sync_panel()`, `ipu_di_enable()`, `ipu_di_disable()`, `ipu_di_get_num()`, `ipu_di_get()`, and `ipu_di_put()`.

## Control Flow
`ipu_di_init()` maps one DI register block, obtains `di0` or `di1` clock, seeds `DI_BS_CLKGEN0`, and stores the instance in `ipu->di_priv`. Clients acquire one DI with `ipu_di_get()`.

Panel setup calls `ipu_di_config_clock()` to select the IPU bus clock or DI clock, program dividers, and set `DI_GEN_DI_CLK_EXT` when needed. `ipu_di_init_sync_panel()` then configures pixel clock data waveforms, chooses interlaced or non-interlaced sync tables, selects the VSYNC counter, programs polarities, and updates `DI_POL`. `ipu_di_adjust_videomode()` adjusts modes to satisfy IPU constraints such as 8-byte horizontal alignment and at least two lines of vertical front porch.

## Dependencies
The file depends on Linux clock, I/O, platform/error helpers, `<video/imx-ipu-v3.h>`, videomode/display flag definitions through included headers, and IPUv3 module enable/disable helpers.

## Integration Points
DI provides timing to DC. `ipu_dc_init_sync()` queries `ipu_di_get_num()` and aligns its sync counter choice with DI counter 5 or 6. `ipu-common.c` creates CRTC child devices for DI0 and DI1, and display clients configure DI before enabling DC/DP/DMFC/IDMAC scanout.

## Risks
- Clock selection allows 1% error when using the IPU clock; modes outside that tolerance switch to DI clock and depend on `clk_set_rate()` success.
- Interlaced and VGA/TVEv2 paths contain hardware-specific counter choices and magic offsets.
- Counter range checks log an error and return from `ipu_di_sync_config()` without propagating failure to callers.
- `ipu_di_enable()` warns on an invalid pixel clock but then still attempts `clk_prepare_enable()`.
- Videomode adjustment can mutate porch/sync values, so callers must treat the adjusted mode as authoritative.

## Test/Build Signals
Useful runtime signals include successful pixel clock programming, expected debug clock rates, valid display timing on DI0/DI1, no counter out-of-range messages, and successful `mode_fixup()`-style calls to `ipu_di_adjust_videomode()`. Build coverage is through `imx-ipu-v3.o`.
