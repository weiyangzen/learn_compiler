# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_hwseq.c

## Purpose
This file implements DCN 2.1-specific HWSS helpers for system aperture setup, optimized power state entry/exit, Renoir workarounds, DMUB/DMCU ABM control, backlight programming, and ABM support checks.

## Important APIs/Data Structures
Key exports are `dcn21_init_sys_ctx`, `dcn21_s0i3_golden_init_wa`, `dcn21_exit_optimized_pwr_state`, `dcn21_optimize_pwr_state`, `dcn21_PLAT_58856_wa`, `dcn21_dmub_abm_set_pipe`, `dcn21_set_abm_immediate_disable`, `dcn21_set_pipe`, `dcn21_set_backlight_level`, and `dcn21_is_abm_supported`. Important structures include `dce_hwseq`, `dc`, `dc_phy_addr_space_config`, `dcn_hubbub_phys_addr_config`, `dc_state`, `pipe_ctx`, `abm`, `panel_cntl`, `dmcu`, and `union dmub_rb_cmd`.

## Control Flow
System-context init copies physical aperture/GART config, reads VM context page table registers, and calls hubbub `init_dchub_sys_ctx`. Power optimization delegates to clock-manager `update_clocks`. `PLAT_58856` temporarily turns DPMS on then off for monitor-off HDMI/PHY PLL state. ABM paths prefer DMCU legacy functions when present; otherwise they send DMUB ABM pipe/backlight commands or use ABM function pointers. ABM support scans pipes and rejects ODM-combined streams.

## Dependencies
The file depends on DCE/DCE110 sequencing, VMID, DCCG/clock manager, DMUB service command definitions, ABM, panel control, and link service interfaces. It uses register-helper macros to read VM page-table base registers.

## Integration Points
`dcn21_init.c`, `dcn301_init.c`, `dcn31_init.c`, and `dcn314_init.c` reuse these functions for ABM, backlight, optimized power state, and system context behavior. It bridges generic HWSS calls to firmware-mediated DMUB behavior.

## Risks
DMUB command formatting must match firmware expectations. ABM paths have multiple backend choices, so DMCU/DMUB detection matters. The PLAT workaround intentionally toggles DPMS state and can affect link state if called on the wrong stream. Register-read page-table base overrides supplied config.

## Test/Build Signals
Build should validate DMUB command structures and function signatures. Runtime signals include ABM pipe assignment, backlight ramping, immediate ABM disable, optimized power-state clock changes, Renoir s0i3 workaround behavior, and system aperture initialization.
