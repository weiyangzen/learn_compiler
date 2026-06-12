# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr_smu_msg.h

## Purpose

This header declares the DCN30 mobile SMU SmartMux message helper.

## Important APIs/Data Structures

- `dcn30m_smu_set_smart_mux_switch(struct clk_mgr_internal *clk_mgr, uint32_t pins_to_set)` is the single exported API.
- `struct clk_mgr_internal` is forward declared.

## Control Flow

The header has no runtime control flow. It allows `dcn30m_clk_mgr.c` to call the mailbox implementation.

## Dependencies

The header includes `core_types.h` for integer types and depends on the implementation for DALSMC register-message behavior.

## Integration Points

It is the interface between the DCN30M clock-manager wrapper and the SMU SmartAccess mailbox helper.

## Risks

The helper returns raw `uint32_t` response data, so callers need firmware-specific interpretation. The API provides no explicit error type.

## Test/Build Signals

Build signal is successful linkage of `dcn30m_clk_mgr.c` with this declaration and implementation. Runtime signal is successful SmartMux mailbox completion.
