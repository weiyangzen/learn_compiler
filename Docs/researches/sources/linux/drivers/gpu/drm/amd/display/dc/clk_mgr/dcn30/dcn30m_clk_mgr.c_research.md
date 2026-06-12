# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr.c

## Purpose

This file provides the DCN30 mobile SmartMux clock-manager callback wrapper.

## Important APIs/Data Structures

- `dcn30m_set_smartmux_switch(struct clk_mgr *clk_mgr_base, uint32_t pins_to_set)` is the sole exported function.
- It converts the public `struct clk_mgr` pointer to `struct clk_mgr_internal` through `TO_CLK_MGR_INTERNAL()`.

## Control Flow

The function receives a pin-selection bitmask, converts the clock manager pointer to internal form, and forwards the request to `dcn30m_smu_set_smart_mux_switch()`. The returned SMU response is propagated to the caller.

## Dependencies

The file depends on `clk_mgr_internal.h`, `dcn30/dcn30m_clk_mgr.h`, and `dcn30m_clk_mgr_smu_msg.h`.

## Integration Points

`dcn30_clk_mgr.c` installs this function in `dcn3_funcs` as `.set_smartmux_switch`, making it available through the generic clock-manager function table on DCN3 platforms that support SmartMux.

## Risks

There is no local SMU-present guard, so correctness depends on the lower mailbox helper and caller policy. The meaning of `pins_to_set` is firmware-defined and not validated here.

## Test/Build Signals

Build signal is successful linkage with `dcn30m_clk_mgr_smu_msg.c`. Runtime signal is a SmartMux switch request returning the expected SMU response through the generic clock-manager callback.
