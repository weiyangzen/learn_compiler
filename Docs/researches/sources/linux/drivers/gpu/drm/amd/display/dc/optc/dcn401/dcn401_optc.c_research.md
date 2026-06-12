# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn401/dcn401_optc.c

## Purpose
This file implements the DCN 4.0.1 OPTC timing-generator variant, including shared ODM memory allocation, 2/3/4-way ODM combine, firmware-assisted DRR/FAMS2 paths, P-state keepout programming, and update-lock helpers.

## Important APIs/Data Structures
- `dcn401_timing_generator_init()` installs `dcn401_tg_funcs` and timing constraints.
- `decide_odm_mem_bit_map()` allocates shared ODM memory bits using first- and second-preferred memory per OPP.
- `optc401_set_odm_combine()` supports 2:1, 3:1, and 4:1 ODM combine and programs last segment width for 3:1.
- `optc401_set_drr()` and `optc401_set_vtotal_min_max()` choose FAMS2, FAMS, or direct register programming.
- `optc401_program_global_sync()`, `optc401_set_vupdate_keepout()`, and `optc401_wait_update_lock_status()` program sync/keepout and lock status behavior.

## Control Flow
ODM combine computes active width from `segment_width` and `last_segment_width`, allocates memory bits, writes source selectors, and sets horizontal division according to combine ratio. Enable and disable use the standard VTG/OTG path with an extra current-master-enable wait on disable. DRR control branches first to FAMS2 DMUB updates when debug/capability versions match, then FAMS v1 DMUB updates, otherwise direct OTG register programming. Global sync writes startup, update, ready, and P-state keepout registers after rejecting a zero startup line.

## Dependencies
The file includes DCN401, DCN30, DCN31, and DCN32 OPTC headers, `reg_helper.h`, `dc.h`, `dcn_calc_math.h`, and `dc_dmub_srv.h`. It uses `MAX_PIPES`, timing-generator base helpers, DMUB DRR service functions, and DC debug/capability state.

## Integration Points
The vtable connects DCN401 hardware to display core timing-generator operations. ODM allocation integrates with multi-pipe resource planning. FAMS/FAMS2 paths integrate with DMUB firmware for DRR and memory-clock switching. P-state keepout and update-lock helpers support global synchronization and atomic update sequencing.

## Risks
ODM memory is shared across OPTCs, and the local allocator assumes higher-level code prevents double allocation between timing generators. The 3:1 ODM path uses 4-pixel transfer timing division and must receive a correct `last_segment_width`. FAMS2 path depends on matching firmware/debug version fields. A zero `vstartup_start` triggers `BREAK_TO_DEBUGGER()` and skips programming.

## Test/Build Signals
Build signals include DCN401 fields such as `OPTC_WIDTH_CONTROL2`, `OTG_PSTATE_REGISTER`, and update-lock fields. Runtime signals include correct 3-way ODM output, no shared ODM memory conflicts, successful FAMS/FAMS2 DRR updates, stable P-state keepout timing, and lock-status waits that do not time out.
