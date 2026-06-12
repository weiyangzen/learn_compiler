# Research: sources/linux/drivers/gpu/drm/amd/display/dc/pg/dcn35/dcn35_pg_cntl.c

## Purpose
This file implements the DCN35 power-gating controller, providing register-level power on/off and status tracking for DSC, HUBP/DPP, HPO, IO clocks, plane/OTG domain, MPCC, OPP, OPTC, DWB, and memory-related domains.

## Important APIs/Data Structures
- `pg_cntl35_create()` allocates `struct dcn_pg_cntl`, installs `pg_cntl35_funcs`, and stores register/mask tables.
- `pg_cntl35_dsc_pg_control()`, `pg_cntl35_hubp_dpp_pg_control()`, `pg_cntl35_hpo_pg_control()`, `pg_cntl35_io_clk_pg_control()`, and `pg_cntl35_plane_otg_pg_control()` perform hardware domain power-gating.
- `pg_cntl35_mpcc_pg_control()`, `pg_cntl35_opp_pg_control()`, `pg_cntl35_optc_pg_control()`, and `pg_cntl35_dwb_pg_control()` maintain software resource-enable state.
- `pg_cntl35_init_pg_status()` seeds resource tracking from hardware PG status, and `pg_cntl35_print_pg_status()` logs domain status.
- `dcn_pg_cntl_destroy()` frees the controller.

## Control Flow
Each hardware PG control path first checks debug and idle-optimization skip conditions, reads current power status, avoids redundant transitions, enables `DC_IP_REQUEST_CNTL` if necessary, writes `DOMAIN_POWER_GATE`, waits for `DOMAIN_PGFSM_PWR_STATUS`, and updates software state arrays. Plane/OTG power-down additionally verifies that all MPCC/OPP/OPTC resources, streams, and DWB are disabled before gating the shared domain.

## Dependencies
The file includes `reg_helper.h`, `core_types.h`, `dcn35_pg_cntl.h`, and `dccg.h`. It depends on DC context debug flags, resource pool pipe count, current-state pipe contexts, PG resource enum indexes, and register helper macros.

## Integration Points
The `pg_cntl_funcs` table is consumed by resource and hardware sequencing code that gates display blocks during idle or feature transitions. Software resource-enable arrays coordinate per-pipe state with shared domain gating. Debug logging integrates through the DC logger.

## Risks
Power-gating decisions depend on accurate software state in `pg_pipe_res_enable` and `pg_res_enable`; missed updates can gate an active shared domain or prevent power-down. Debug flags and `idle_optimizations_allowed` intentionally skip operations, which can mask test expectations. Domain mappings are hardcoded, so ASIC register-map mismatch is high risk.

## Test/Build Signals
Build signals include successful register-field table compatibility for all `DOMAIN*_PG_*` fields. Runtime signals include PG status transitions to 0 for power-on and 2 for power-off, no wait timeouts, correct skip behavior under debug flags, and PG status logs matching hardware state.
