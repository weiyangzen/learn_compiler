# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr.h

## Purpose

This header declares the DCN30 mobile SmartMux switch callback exposed to the generic clock manager.

## Important APIs/Data Structures

- `dcn30m_set_smartmux_switch(struct clk_mgr *clk_mgr_base, uint32_t pins_to_set)` is the only public declaration.
- No mobile-specific clock-manager structure is declared.

## Control Flow

There is no runtime flow in the header. Including code installs or calls the SmartMux switch wrapper implemented in `dcn30m_clk_mgr.c`.

## Dependencies

Callers must have `struct clk_mgr` and `uint32_t` visible through their includes. The implementation depends on the DCN30M SMU message helper.

## Integration Points

The declaration is consumed by `dcn30_clk_mgr.c` when filling the `.set_smartmux_switch` callback in `dcn3_funcs`.

## Risks

The API does not document the pin bit encoding, so callers must rely on platform/firmware knowledge. It returns raw SMU response data with no typed status wrapper.

## Test/Build Signals

Build signal is successful compilation of DCN30 code using the declaration. Runtime validation is a successful SmartMux switch through the clock-manager callback.
