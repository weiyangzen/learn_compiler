# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr_vbios_smu.h

## Purpose

This header exposes the Raven 1 VBIOS SMU DISPCLK setter used by the RV1 clock manager internal function table.

## Important APIs/Data Structures

- `rv1_vbios_smu_set_dispclk(struct clk_mgr_internal *clk_mgr, int requested_dispclk_khz)` is the single declared API.
- No data structures are exported; the implementation keeps message IDs and register definitions private.

## Control Flow

The header has no runtime control flow. At compile time it allows `rv1_clk_mgr.c` to bind `.set_dispclk` to the VBIOS SMU implementation.

## Dependencies

The declaration depends on a visible `struct clk_mgr_internal` type from includers. It pairs directly with `rv1_clk_mgr_vbios_smu.c`.

## Integration Points

The exported function is the bridge from DC clock-manager policy into the MP1 VBIOS SMU mailbox path for DISPCLK changes.

## Risks

Only the DISPCLK operation is exposed, so any future RV1 DPREFCLK or other SMU message support would require extending this interface. Callers must pass kHz and interpret the return as kHz, while the implementation internally converts to MHz.

## Test/Build Signals

Successful compilation of `rv1_clk_mgr.c` against this header and successful linkage with `rv1_clk_mgr_vbios_smu.c` are the primary build signals. Runtime evidence comes from Raven DISPCLK changes completing through SMU.
