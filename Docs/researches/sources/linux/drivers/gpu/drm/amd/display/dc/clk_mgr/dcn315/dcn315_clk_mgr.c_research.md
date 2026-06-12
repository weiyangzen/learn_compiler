# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_clk_mgr.c

## Purpose
This file implements the DCN 3.1.5 clock manager, including runtime clock programming, idle-power handling, watermark construction, SMU DPM-table import, and object construction/destruction.

## Important APIs/Data Structures
- `dcn315_update_clocks()` manages DTBCLK, low-power state, DCFCLK, deep-sleep DCFCLK, DPPCLK, DISPCLK, DPP DTO programming, and DMUB clock notification.
- `dcn315_clk_mgr_construct()` wires `dcn315_funcs`, allocates SMU-visible watermark and DPM buffers, queries SMU version and DPREFCLK, selects watermark defaults, and optionally imports PMFW DPM data.
- `dcn315_clk_mgr_helper_populate_bw_params()` converts `DpmClocks_315_t` into generic bandwidth clock-limit entries.
- `dcn315_build_watermark_ranges()` converts generic watermark entries into the DCN315 SMU table layout.
- `UNSUPPORTED_DCFCLK` is used to lock p-state by requesting an intentionally unsupported DCFCLK when p-state change is unsupported.

## Control Flow
Clock updates short-circuit on `skip_clock_update`, update z-state tracking, handle DTBCLK enable/disable, and move between low-power and mission modes by sending display-idle optimization messages. If p-state change is unsupported, the requested DCFCLK is overridden with `UNSUPPORTED_DCFCLK`. DISPCLK changes temporarily disable selected OTGs, apply debug minimum clamps, then re-enable OTGs. DPPCLK lowering updates DTOs before lowering the global clock; raising does the opposite. Construction imports the DPM table only when p-state support is enabled and integrated BIOS info is present.

## Dependencies
The file depends on common DCN clock helpers (`dce12`, `dcn20`, `dcn31`), link service, DMUB service, `dm_helpers`, core DC types, and DCN315 SMU wrappers/data from `dcn315_smu.h`.

## Integration Points
`dcn315_funcs` plugs into the generic `clk_mgr` interface and reuses DCN31 initialization/equality helpers. The SMU wrappers handle all PMFW communication. DCCG DTO updates use the DCN20 helper. The DMUB notify-clocks command informs firmware of final display clock state.

## Risks
The active-display and OTG workaround logic depends on link encoder `is_dig_enabled()` state and can be fragile across DPMS, virtual signals, or missing plane state. The p-state lock uses a magic unsupported DCFCLK value, so firmware behavior must remain compatible. Bandwidth table population assumes usable enabled counts and sorted DF p-state behavior. Allocation failures fall back to dummy memory and suppress table transfer through zero MC addresses.

## Test/Build Signals
Build coverage should include DCN315-specific SMU headers and MP offsets. Runtime signals include a positive SMU version, correct DPREFCLK readback, SMU DPM logs during construction, no DCFCLK_DPM/timeout warnings, and stable display behavior across p-state lock/unlock, DISPCLK changes, and low-power entry/exit.
