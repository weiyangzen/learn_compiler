# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn31/dcn31_dccg.c

## Purpose
This file implements the DCN 3.1 Display Clock Generator (`dccg`) backend. It programs DPP clock DTOs, HPO DP stream clocks, 32-bit symbol clocks, PHY symbol clocks, DTB/audio DTOs, DSC clock gating, pixel add/drop controls, display-clock change mode, and a broad register-state snapshot helper.

## Important APIs and Data Structures
- `dccg31_create()` allocates `struct dcn_dccg`, attaches `dccg31_funcs`, and stores register, shift, and mask tables.
- `dccg31_update_dpp_dto()` computes an 8-bit phase/modulo ratio from `dccg->ref_dppclk` to requested per-pipe DPP clock.
- `dccg31_set_dtbclk_dto()` and `dccg31_set_audio_dtbclk_dto()` program DTB and audio DTO phase/modulo values from `struct dtbclk_dto_params`.
- `dccg31_enable_symclk32_se/le()`, disable counterparts, and `dccg31_set_physymclk()` route HPO and PHY symbol clocks.
- `dccg31_read_reg_state()` fills `struct dcn_dccg_reg_state` with many raw DCCG register reads for diagnostics.
- `dccg31_funcs` is the integration vtable consumed through `struct dccg`.

## Control Flow
Initialization disables HPO stream-encoder SYMCLK32 sources, clears LE root gating, disables DP stream clocks when the debug bit asks for root clock optimization, and releases forced PHY symbol clocks. Clock programming functions are mostly switch statements over hardware instances, where valid instances update a small set of register fields and invalid instances call `BREAK_TO_DEBUGGER()`. DTO paths enable hardware only when reference and requested clocks are nonzero; otherwise they disable DTOs and clear phase/modulo registers. DTB DTO selection waits for enable status before selecting the pipe DTO source.

## Dependencies
The file depends on `reg_helper.h` register macros, `core_types.h`, `dcn31_dccg.h`, older `dcn20_dccg` helpers, and ASIC identity constants from `dal_asic_id.h`. It relies on `struct dccg`, `struct dcn_dccg`, `struct dc_context`, `struct dc_debug_options`, `struct dc_crtc_timing`, `div_u64`, `ASSERT`, and Linux allocation via `kzalloc_obj`.

## Integration Points
The file plugs into the display core through the `dccg_funcs` table. It reuses DCN 2.x helpers for FIFO error override, refclk setup, low-power memory, and clock-gating compatibility. Later DCCG variants in this group reuse many exported DCN 3.1 functions directly, especially symbol-clock control, audio DTO programming, display-clock change mode, OTG pixel add/drop, and register-state reading.

## Risks
Instance switch statements silently depend on the register list matching hardware instance counts. DTO arithmetic clamps phase to `0xff`, so unexpectedly high requested clocks are asserted but still programmed at the maximum. `dccg31_read_reg_state()` reads many registers that are not listed in the local DCN31 register macro, so it depends on later or wider register tables being present in the configured `regs`. The Yellow Carp B0 PHY mux workaround remaps selected sources and could be wrong if applied to the wrong ASIC identity.

## Test and Build Signals
Build coverage comes from compiling the AMD display driver with a DCN 3.1 resource table that supplies `DCCG_REG_LIST_DCN31()` and `DCCG_MASK_SH_LIST_DCN31()`. Runtime smoke signals include successful display bring-up, HPO DP/HDMI clock enable and disable paths, DSC clock toggling, no DTO enable wait timeouts, and valid dumps from `dccg_read_reg_state`.
