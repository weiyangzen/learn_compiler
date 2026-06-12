# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn35/dcn35_dccg.c

## Purpose
This file implements the DCN 3.5 DCCG backend. It extends the earlier DTB/DPP/pixel-rate functionality with extensive root clock gating controls, explicit source-selection helpers for DPP, DSC, DTBCLK_P, DP stream, PHY symbol, SYMCLK32, and SYMCLK front-end/backend clocks, plus global fine-grain clock-gating support.

## Important APIs and Data Structures
- Public entry points include `dccg35_create()`, `dccg35_init()`, `dccg35_update_dpp_dto()`, `dccg35_dpp_root_clock_control()`, `dccg35_enable/disable_dscclk()`, `dccg35_enable/disable_symclk_se()`, `dccg35_disable_symclk32_se()`, `dccg35_set_dpstreamclk_root_clock_gating()`, and `dccg35_enable_global_fgcg_rep()`.
- Internal enums describe software-level clock sources for SYMCLK FE/BE, PHY symbol clocks, DTBCLK, DPPCLK, DP/HDMI stream clocks, SYMCLK32 SE/LE, and DSC clocks.
- RCG helper families include `dccg35_set_*_rcg()`, `dccg35_set_*_src_new()`, and composed enable/disable helpers such as `dccg35_enable_dpp_clk_new()`.
- Two function tables exist: `dccg35_funcs` is installed by `dccg35_create()`, while `dccg35_funcs_new` is referenced only to keep callback-style code compiled.

## Control Flow
The active `dccg35_funcs` path largely follows the DCN 3.14/3.2 model with added gate-disable handling and debug logging. DPP DTO update ungates DPP root clock, writes DTO phase/modulo, enables DPPCLK, or disables and regates when no clock is requested. DTB DTO setup gates DTBCLK_P while active, writes DTO registers, waits for enable status, and avoids touching `PIPE_DTO_SRC_SEL` in the main path because pixel-clock programming handles it. DP stream clock setup configures DTBCLK_P, enables the selected `DPSTREAMCLK#`, and toggles root gate bits. SYMCLK SE disable counts other front-ends attached to a backend before disabling backend clocks for MST-style sharing.

The callback/new path composes source-selection and RCG operations more explicitly. It first ungates, switches source to a functional clock, and regates only after switching back to refclk. However, `dccg35_create()` assigns `dccg35_funcs`, not `dccg35_funcs_new`, so the callback path is dormant in this file.

## Dependencies
The file depends on `resource.h`, `logger_types.h`, `dcn35_dccg.h`, DCN 2.x helpers, and many DCN 3.1 functions. It relies heavily on `dc->debug.root_clock_optimization` flags to decide whether to manipulate gate-disable registers. Register access uses `REG_UPDATE`, `REG_UPDATE_2`, `REG_SET_2`, `REG_GET`, `REG_WAIT`, and debug logging macros.

## Integration Points
The constructor exposes `dccg35_funcs` to the display core. Later DCN 4.2 code reuses several DCN 3.5 functions, including DPP DTO/root control, DSC clock control, SYMCLK SE control, root gate disable control, and register-state readback. The file also keeps compatibility hooks for DCN 2.x refclk setup, clock gating, memory low power, and S0i3 workaround detection.

## Risks
The file contains both active and dormant function tables; changes to the callback/new helpers will not affect runtime unless the constructor is changed. Several root-gating bits use inverted semantics (`*_GATE_DISABLE`) and helper parameters vary between `enable`, `allow_rcg`, `disallow_rcg`, and `power_on`, which raises maintenance risk. Some sections leave commented-out gate updates, suggesting hardware sequencing sensitivity. The helper `dccg35_is_symclk32_se_src_functional_le_new()` always reads `SYMCLK32_SE3` fields regardless of input instance, which would be risky if the dormant path became active. DTO and pixel-divider programming depends on correct OTG instance bounds.

## Test and Build Signals
Build signals include successful compilation of both active and dormant code paths with the DCN35 mask list. Runtime signals include DPP clock on/off without hangs, no DTO enable wait timeouts, correct MST SYMCLK backend retention until the last front-end disconnects, stable DP stream root gating, correct DSC clock toggling with ramp delays, and useful `DC_LOG_DEBUG` traces for DPP, DTB, DP stream, and PHY clock operations.
