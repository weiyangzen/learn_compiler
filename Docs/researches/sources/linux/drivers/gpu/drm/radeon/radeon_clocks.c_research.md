# Research: sources/linux/drivers/gpu/drm/radeon/radeon_clocks.c

## Purpose

This file handles legacy radeon clock discovery and programming. It reads engine and memory clocks from PLL registers, obtains clock limits/defaults from AtomBIOS, COMBIOS, Open Firmware, or generic fallbacks, computes legacy PLL divisors, programs legacy engine clocks, and controls clock-gating behavior on pre-AVIVO/R300-era hardware families.

## Important APIs/Data Structures

- `radeon_legacy_get_engine_clock()` and `radeon_legacy_get_memory_clock()` return current SCLK/MCLK in 10 kHz units by decoding legacy PLL registers.
- `radeon_get_clock_info()` is the main initialization entry point for `rdev->clock` and current PM clocks.
- `radeon_legacy_set_engine_clock()` computes and programs a new legacy engine clock through SPLL reset/sleep/divider sequencing.
- `radeon_legacy_set_clock_gating()` enables or disables dynamic clock gating by writing many family-specific PLL/display/memory clock control bits.
- `calc_eng_mem_clock()` computes feedback and post dividers for requested clocks using SPLL reference data.
- Under `CONFIG_OF`, `radeon_read_clocks_OF()` reads `ATY,RefCLK`, `ATY,SCLK`, and `ATY,MCLK` properties from Open Firmware device tree nodes.

## Control Flow

- Clock initialization first asks AtomBIOS or COMBIOS depending on `rdev->is_atom_bios`; if that fails it tries Open Firmware; if that also fails it uses hardcoded generic defaults for non-AVIVO hardware.
- After source-specific data is found, `radeon_get_clock_info()` normalizes missing reference dividers, fills PLL post/ref/feedback ranges for PPLL, P2PLL, DCPLL, SPLL, and MPLL, and seeds `rdev->pm.current_sclk/current_mclk`.
- Legacy clock reads decode feedback, reference, and post-dividers from `RADEON_M_SPLL_REF_FB_DIV`, `RADEON_SCLK_CNTL`, and `RADEON_MCLK_CNTL`, returning zero when reference divider is invalid.
- Legacy engine clock programming selects a post divider based on target frequency, computes feedback divider, switches clock source, sleeps/resets SPLL, writes feedback and gain bits, releases reset/sleep, selects the post divider, and restores crystal input behavior with required delays.
- Clock gating has separate branches for single-CRTC chips, R300/RS400/RS480/RV350+ variants, older multi-CRTC chips, and disable paths. It toggles force-on bits, dynamic stop latency, display pixel clock always-on bits, and memory-clock dynamic bits.

## Dependencies

- Depends on radeon PLL/register access macros (`RREG32_PLL`, `WREG32_PLL`, `RREG32`) and many legacy register bit definitions from `radeon_reg.h`.
- Calls BIOS clock readers from AtomBIOS/COMBIOS paths: `radeon_atom_get_clock_info()` and `radeon_combios_get_clock_info()`.
- Uses ASIC predicates and family IDs from `radeon_asic.h` and radeon core state.
- Optional Open Firmware support depends on device-tree APIs under `CONFIG_OF`.
- Uses kernel delay primitives (`udelay()`, `mdelay()`) for PLL sequencing and clock-gating stabilization.

## Integration Points

- Device initialization calls `radeon_get_clock_info()` before display PLL programming and power management rely on clock limits/defaults.
- Power management uses `rdev->clock.default_sclk/default_mclk` and `rdev->pm.current_sclk/current_mclk` seeded here.
- Legacy ASIC PM paths call `radeon_legacy_set_engine_clock()` and `radeon_legacy_set_clock_gating()` when changing performance state or dynamic clocking behavior.
- AtomBIOS/COMBIOS parsing provides preferred data, while this file supplies fallback and legacy register-level behavior.

## Risks

- PLL programming is timing-sensitive and hardware-family-specific. Wrong divider or reset sequencing can hang display or engine clocks.
- Generic fallback values are approximations and explicitly incomplete for AVIVO, so missing BIOS/OF data can reduce reliability.
- Clock-gating branches contain many chip-revision exceptions. Simplifying them can reintroduce known lockups on older R200/R300/RV/RS families.
- Legacy clock reads return zero on invalid reference dividers; callers must tolerate missing defaults and fallback to ASIC clock getters when available.
- Delays are fixed and not status-driven in several paths, so hardware with slower transitions may be fragile.

## Test/Build Signals

- Build signal: all legacy register macros, family IDs, BIOS helper prototypes, and optional OF APIs must resolve.
- Probe signal: logs may show device-tree or generic clock info; initialized `rdev->clock` should contain nonzero default SCLK/MCLK and valid PLL ranges.
- Runtime signal: legacy power-state transitions should change engine clocks without GPU hangs and preserve display operation.
- Regression signal: display corruption, lockups after enabling clock gating, zero default clocks, or incorrect max pixel clock indicate problems in this file's initialization or register sequencing.
