# Research: sources/linux/drivers/gpu/drm/amd/display/dc/pg/dcn42/dcn42_pg_cntl.c

## Purpose
This file implements the DCN42 power-gating controller, extending the DCN35-style controller with DSC clock control, global FCGC coordination, separate memory and DIO domains, and DCN42-specific software resource tracking.

## Important APIs/Data Structures
- `pg_cntl42_create()` allocates and initializes `struct dcn_pg_cntl` with `pg_cntl42_funcs`.
- `pg_cntl42_dsc_pg_control()` coordinates DSC clock enable/disable with DSC domain power gating.
- `pg_cntl42_hubp_dpp_pg_control()`, `pg_cntl42_hpo_pg_control()`, and `pg_cntl42_dio_pg_control()` temporarily disable global FCGC around power-on transitions when supported by DCCG.
- `pg_cntl42_io_clk_pg_control()` tracks DCCG/DCOH/DCIO, while `pg_cntl42_mem_pg_control()` tracks DCHUBBUB/DCHVM.
- `pg_cntl42_plane_otg_pg_control()` gates the shared MPC/OPP/OPTC domain only when all related resources and streams are disabled.

## Control Flow
Control functions follow the standard pattern: skip under debug/idle conditions, check current status, avoid redundant transitions, enable `IP_REQUEST_EN`, optionally manipulate DCCG FCGC or clocks, write `DOMAIN_POWER_GATE`, wait for the target FSM status, then update software state. `init_pg_status()` snapshots hardware status into per-resource arrays for all pipe and global domains.

## Dependencies
The file includes `reg_helper.h`, `core_types.h`, `dcn42_pg_cntl.h`, and `dccg.h`. It depends on DCCG function pointers such as `enable_dsc`, `disable_dsc`, and `dccg_enable_global_fgcg`, DC debug flags, resource-pool pipe count, and current DC state.

## Integration Points
The `pg_cntl42_funcs` table is used by DCN42 resource/hardware sequencing to manage power states. DCCG integration ensures clocks and global fine-grain clock gating are coordinated with domain power transitions. Software PG arrays inform shared-domain gating decisions.

## Risks
DCCG function pointers are optional and must be checked before use; missing clock hooks change behavior. IO and memory power-down require software resource-enable state to indicate all subresources are safe. Separate DIO and IO-clock domains increase the chance of inconsistent tracking. Debug skip flags can leave hardware powered while software callers expect a transition.

## Test/Build Signals
Build signals include successful linkage of DCCG callbacks and domain 26 register fields. Runtime signals include DSC clock toggling with DSC PG, no PG FSM wait timeouts, correct global FCGC disable/reenable around power-on, and accurate status after `pg_cntl42_init_pg_status()`.
