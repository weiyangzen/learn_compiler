# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.h

## Purpose

This header defines the DCN401 clock-manager object extension and its deferred block-sequence command model. It exposes construction, destruction, initialization, DC-mode detection, and max-clock query entry points for the DCN401 clock manager.

## Important APIs and Data Structures

- `DCN401_CLK_MGR_MAX_SEQUENCE_SIZE` caps an update sequence at 30 operations.
- `union dcn401_clk_mgr_block_sequence_params` stores typed parameter bundles for each supported sequence action, including display count, hard-min clocks, idle hardmins, deep-sleep DCFCLK, pstate support, CAB ways, DMUB wait control, DRR status, DPP/DTB DTO updates, dentist updates, and PSR wait-loop updates.
- `enum dcn401_clk_mgr_block_sequence_func` enumerates the sequence operations executed by the C implementation.
- `struct dcn401_clk_mgr_block_sequence` pairs one parameter union with one enum value.
- `struct dcn401_clk_mgr` embeds `struct clk_mgr_internal` and owns the fixed block-sequence array.
- Public declarations include `dcn401_init_clocks`, `dcn401_is_dc_mode_present`, `dcn401_clk_mgr_construct`, `dcn401_clk_mgr_destroy`, and `dcn401_get_max_clock_khz`.

## Control Flow

The header describes the shape of a two-stage update pipeline. The implementation builds an array of enum-tagged commands, fills the corresponding union fields, and then dispatches each command through a switch. This keeps clock-decision logic separated from side-effect execution while preserving strict ordering of SMU, dentist, DTO, and DMCU operations.

## Dependencies

The header relies on external definitions for `uint32_t`, `uint16_t`, `bool`, `struct clk_mgr_internal`, `struct clk_mgr`, `struct dc_context`, `struct dc_state`, `struct dccg`, `struct dmcu`, and `enum clk_type`. Those are expected from the surrounding AMD display clock-manager include graph.

## Integration Points

`dcn401_clk_mgr.c` owns the implementation and uses the sequence structures during `update_clocks`. The clock-manager object is returned as `struct clk_mgr_internal *` to the display resource construction path. The max-clock and DC-mode helpers are exposed for higher-level display policy and validation code.

## Risks

The fixed sequence size is a hard limit but the type system does not prevent the builder from appending too many steps. The parameter union requires every dispatcher case to read only the active member; adding new enum values needs synchronized updates to the union and executor switch. Because some parameters are output pointers, sequence execution depends on referenced clock fields remaining valid for the whole update call.

## Test and Build Signals

Compile-time validation should catch enum/switch drift only if warnings are enabled; otherwise missing cases can fall into the default debugger break. Runtime validation should stress update paths with many simultaneous changes, such as display count, DCFCLK, UCLK/FCLK, DPPCLK, DISPCLK, DTBCLK, FAMS, DRR, and PSR changes, to ensure the 30-step cap is not exceeded.
