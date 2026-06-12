# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn30/dcn30_optc.c

## Purpose
This source implements DCN3.0 timing-generator extensions, especially updated lock register layout, blank color extension registers, DRR trigger/change controls, DSC setup adjustments, two- and four-way ODM combine, update-pending queries, timing double-buffer setup, DMUB-mediated DRR min/max updates, and the DCN30 vtable.

## Important APIs/Data Structures
- Public APIs include `optc3_triplebuffer_lock()`, `optc3_lock_doublebuffer_enable()`, `optc3_lock_doublebuffer_disable()`, `optc3_lock()`, `optc3_set_out_mux()`, `optc3_program_blank_color()`, `optc3_set_drr_trigger_window()`, `optc3_set_vtotal_change_limit()`, `optc3_set_dsc_config()`, `optc3_set_odm_bypass()`, `optc3_set_odm_combine()`, pending-query helpers, `optc3_wait_drr_doublebuffer_pending_clear()`, `optc3_set_vtotal_min_max()`, `optc3_tg_init()`, and `dcn30_timing_generator_init()`.
- Static `optc3_set_timing_double_buffer()` controls DRR timing double buffering.
- `dcn30_tg_funcs` combines DCN1, DCN2, and DCN3-specific callbacks.

## Control Flow
DCN3 lock helpers use `OTG_GLOBAL_CONTROL2` for update-lock selection and newer DB coordinate fields in `OTG_GLOBAL_CONTROL0/1/4`. Blank color programming writes base and extended color bits. DSC setup delegates to DCN2 then forces `OTG_V_SYNC_MODE` to 0. ODM bypass programs four segment selectors with unused segments set to `0xf`; combine supports two or four OPPs, computes a memory mask, programs segment sources, segment width, horizontal divide mode, and `opp_count`. DRR min/max programming uses DMUB when `mclk_sw` is available and FAMS is enabled, otherwise falls back to DCN1 register writes.

## Dependencies
The file includes `reg_helper.h`, `dcn30_optc.h`, `dc.h`, `dcn_calc_math.h`, `dc_dmub_srv.h`, `dml/dcn30/dcn30_fpu.h`, and `dc_trace.h`. It reuses DCN1 and DCN2 helper functions and depends on DMUB caps/debug flags for DRR.

## Integration Points
DCN30 resource setup calls `dcn30_timing_generator_init()`. The vtable serves high-resolution ODM combine, DSC, DRR, blanking, update locks, GSL, CRC, and pending-status queries for DCN3 display pipelines. DMUB firmware integration is used for some DRR updates.

## Risks
ODM combine memory masks depend on OPP IDs and support only two or four OPPs. Lock coordinate programming subtracts fixed offsets from blank start and can underflow if timing margins are unexpectedly small. DMUB-mediated DRR behavior depends on firmware capability and debug flags. The static timing-double-buffer API is declared in the header as public-like but implemented static here under a different visibility pattern.

## Test/Build Signals
Build signals include successful linkage with DCN1/DCN2 helpers and DMUB service symbols. Runtime signals include correct two-/four-way ODM output, no update-lock timeouts, correct blank color high bits, DRR behavior with and without DMUB, pending-query accuracy, and DSC modes displaying correctly.
