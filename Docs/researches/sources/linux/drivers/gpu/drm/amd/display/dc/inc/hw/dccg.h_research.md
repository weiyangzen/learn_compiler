# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/dccg.h

## Purpose
`dccg.h` defines the Display Clock Generator abstraction. It controls DPP DTOs, DP/DTB/audio DTOs, stream and PHY symbol clocks, DSC clocks, pixel-rate dividers, root clock gating, memory low power, and DCCG register-state reporting.

## Important APIs/data structures
Enums define PHYD32 clock sources, PHY symbol clock sources, stream clock sources, DISPCLK change mode, and pixel-rate dividers. `struct dp_dto_params` describes DP DTO programming inputs: OTG instance, signal type, stream clock source, pixel clock, and reference clock. `struct dtbclk_dto_params` describes DTB/audio DTO programming using timing, OTG, pixel clock, requested audio DTBCLK, ODM segment count, reference DTBCLK, and HDMI flag.

`struct dcn_dccg_reg_state` captures a broad set of DCCG registers for diagnostics. `struct dccg` stores context, function table, per-pipe DPP clocks, reference DPP clock, and DPP clock-gating state.

`struct dccg_funcs` exposes DPP DTO updates, ref-frequency query, FIFO error override, pixel add/drop, initialization, clock gating controls, HPO stream/symbol clock controls, PHY symbol clock controls, DTB/audio DTOs, DISPCLK change mode, DSC clock enable/disable/reference/DTO, pixel-rate dividers, valid pixel-rate programming, DIO FIFO resync, DPP root clock control, DP DTO setup, DCCG register reads, and global FGCg enable.

## Control flow
Clock manager and HWSS call DCCG functions after validation selects target clocks and link rates. DCCG configures DTOs and clock roots before or during pipe/stream enable, adjusts dividers for pixel-rate policies, and gates clocks during power transitions.

## Dependencies
The header includes `dc_types.h` and `hw_shared.h`, using signal, timing, and max-pipe definitions.

## Integration points
`resource_pool` owns a DCCG. `clk_mgr` is created with DCCG. `hw_sequencer.h` block-sequence parameters include DCCG DTO and DSC clock operations.

## Risks
Clock-source selection is signal- and link-generation-specific. Suspicious duplicate declaration text appears in `set_dpstreamclk`; compile coverage is required. Wrong pixel-rate dividers or DSC clock programming can break timing, DSC, or audio.

## Test/build signals
Build signals include all ASIC DCCG implementations matching this vtable. Runtime signals include stable DP/HDMI/eDP modes, DSC operation, HPO DP clocks, audio clocks, pixel-rate-divider correctness, and no FIFO resync or underflow issues during clock changes.
