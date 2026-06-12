# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn20/dcn20_optc.c

## Purpose
This source implements DCN2.0 timing-generator extensions over DCN1.0, adding ODM source selection and combine/bypass, DSC configuration, global swap lock controls, DWB source selection, vblank alignment, triple/double-buffer lock handling, manual trigger programming, CRC stream-combine setup, DRR last-used readback, and a DCN20 vtable.

## Important APIs/Data Structures
- Public APIs include `optc2_enable_crtc()`, `optc2_set_gsl()`, `optc2_set_gsl_source_select()`, `optc2_set_dsc_config()`, `optc2_get_dsc_status()`, `optc2_set_odm_bypass()`, `optc2_set_odm_combine()`, `optc2_get_optc_source()`, `optc2_triplebuffer_lock()`, `optc2_triplebuffer_unlock()`, `optc2_lock_doublebuffer_enable()`, `optc2_lock_doublebuffer_disable()`, `optc2_setup_manual_trigger()`, `optc2_program_manual_trigger()`, `optc2_configure_crc()`, `optc2_get_last_used_drr_vtotal()`, and `dcn20_timing_generator_init()`.
- Static helpers include `optc2_set_dwb_source()` and `optc2_align_vblanks()`.
- `dcn20_tg_funcs` installs mostly DCN1 functions plus DCN2-specific enable, locks, DSC, DWB, ODM, GSL, manual trigger, and CRC behavior.

## Control Flow
CRTC enable selects the matching OPP as source, enables VTG, then sequences `OTG_MASTER_EN`. ODM bypass selects one segment, disables segment one, sets memory config, and updates horizontal divide. ODM combine asserts two OPPs, calculates a memory mask from OPP IDs, programs segment sources and width, enables divide-by-two timing, and records `opp_count`. GSL setup writes group membership and source-select registers. Triple/double-buffer locks program master update-lock selection, keepout windows, and DB coordinates around blanking. CRC configuration first writes DSC/ODM CRC combine fields, then delegates to DCN1 CRC programming.

## Dependencies
The file includes `reg_helper.h`, `dcn20_optc.h`, and `dc.h`. It relies heavily on DCN1 helpers from `dcn10_optc.c`, generated DCN20 register fields, `div_u64` math for vblank alignment, and timing/debug data in `struct optc`.

## Integration Points
DCN20 resource setup calls `dcn20_timing_generator_init()`. Display mode programming uses the vtable for DSC, ODM combine, GSL, DWB source selection, CRC, DRR readback, and vblank alignment. Later DCN30/DCN301 code reuses many `optc2_*` helpers.

## Risks
ODM combine assumes exactly two OPPs and computes memory masks from OPP IDs; invalid IDs or counts can corrupt memory selection. `optc2_align_vblanks()` disables and re-enables a slave OTG and depends on precise clock math and update-lock restoration. Double-buffer lock positions subtract fixed offsets from blank start and depend on `opp_count`. Manual trigger setup contains firmware workaround comments and hard-coded trigger source values.

## Test/Build Signals
Build signals include successful linking with DCN1 helpers. Runtime signals include successful DCN20 modesets, ODM combine/bypass behavior, DSC enable/status readback, GSL synchronization, DWB capture source selection, CRC over DSC/ODM streams, DRR last-used readback, and no lock/wait timeouts.
