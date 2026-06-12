# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn32/dcn32_dccg.c

## Purpose
This file implements the DCN 3.2 DCCG variant. It focuses on DTBCLK_P and DP stream clock routing, one-quarter pixel-rate DTB DTO generation, HDMI-aware valid-pixel-rate handling, pixel-rate divider programming, and dentist/FIFO synchronization while reusing several DCN 3.1 operations.

## Important APIs and Data Structures
- `dccg32_create()` allocates `struct dcn_dccg` and installs `dccg32_funcs`.
- `dccg32_set_dtbclk_dto()` programs per-OTG DTB DTO phase/modulo and pipe source selection.
- `dccg32_set_dpstreamclk()` always configures DTBCLK_P from `DTBCLK0` for the OTG and then enables/disables `DPSTREAMCLK#`.
- `dccg32_set_valid_pixel_rate()` wraps DTB DTO setup with `is_hdmi = true`.
- `dccg32_get_pixel_rate_div()` and `dccg32_set_pixel_rate_div()` manage K1/K2 divider fields.
- `dccg32_trigger_dio_fifo_resync()` updates dentist WDIVIDER only if the read divider is nonzero.

## Control Flow
DTB DTO programming computes requested DTB clock as `pixclk_khz / 4`, writes modulo and phase when both reference and request exist, waits for enable status, sets pixel-rate divider to 1:1, and selects DTO source `2`. On disable, it clears DTO registers and selects pipe source `0` for HDMI or `1` otherwise. DP stream clock setup programs DTBCLK_P before switching the selected DP stream clock by `dp_hpo_inst`. The function table reuses `dccg31_init()` and DCN 3.1 symbol/PHY/audio helpers.

## Dependencies
The file depends on `dcn32_dccg.h`, DCN 2.x helpers, DCN 3.1 functions declared through the header, and register macros from `reg_helper.h`. It uses `enum streamclk_source`, `enum pixel_rate_div`, `struct dtbclk_dto_params`, and the generic `struct dccg_funcs` interface.

## Integration Points
The exported constructor is used by DCN 3.2 resource code. Through `dccg32_funcs`, display core callers get DCN 3.2-specific implementations for DP stream clocks, DTB DTOs, valid-pixel-rate setup, pixel dividers, DTBCLK_P selection, and DIO FIFO resync while using DCN 3.1 init and symbol-clock controls.

## Risks
The function assumes no use case needs DPREFCLK as the DTBCLK source during DP stream setup. DTB DTO phase uses a simplified scaling rather than a full ratio division. The disable path changes pipe DTO source differently for HDMI and non-HDMI; incorrect `is_hdmi` input can route pixel timing to the wrong source. Pixel-rate divider programming ignores unchanged values, so stale hardware state must be read correctly.

## Test and Build Signals
Compilation should validate the DCN 3.2 mask list and reused DCN 3.1 symbols. Runtime signals include stable HDMI and HPO DP modes, correct `OTG_PIXEL_RATE_DIV` readback, DTB DTO enable status completion, no DIO FIFO errors after resync, and correct behavior when DTOs are disabled for HDMI versus non-HDMI paths.
