# Research: sources/linux/drivers/gpu/drm/i915/display/i9xx_wm.c

## Purpose

`i9xx_wm.c` implements legacy Intel display FIFO watermark programming for i9xx/GMCH-era hardware, G4x, Valleyview/Cherryview, and Ironlake-through-Broadwell style PCH-split platforms. It computes plane, cursor, sprite, FBC, low-power, CxSR, HPLL, PM5, and DDR DVFS watermark states, then installs the right `intel_wm_funcs` callback table for the current display platform.

## Important APIs and data structures

- Public entry points: `intel_set_memory_cxsr()`, `ilk_disable_cxsr()`, `ilk_wm_sanitize()`, and `i9xx_wm_init()`.
- Core local structs: `intel_watermark_params` describes FIFO geometry and limits; `intel_wm_config` summarizes active-pipe/sprite constraints; `cxsr_latency` models Pineview self-refresh latency table rows; `ilk_wm_maximums` carries per-level primary/sprite/cursor/FBC limits.
- The code operates on watermark state embedded in `intel_crtc_state` and `intel_crtc`: `wm.g4x`, `wm.vlv`, `wm.ilk`, FIFO state, intermediate/optimal states, and hardware snapshots in `display->wm`.
- Platform callback tables (`ilk_wm_funcs`, `vlv_wm_funcs`, `g4x_wm_funcs`, `pnv_wm_funcs`, `i965_wm_funcs`, `i9xx_wm_funcs`, `i845_wm_funcs`, `nop_funcs`) are the integration contract with the display core.

## Control flow

- Initialization starts in `i9xx_wm_init()`, which chooses a watermark backend from platform flags and display generation. PCH-split platforms get ILK-style atomic watermarks; VLV/CHV get VLV watermarks; G4x gets G4x watermarks; older generations get immediate update callbacks.
- CxSR control flows through `intel_set_memory_cxsr()`, which serializes with `display->wm.wm_mutex`, calls `_intel_set_memory_cxsr()`, and mirrors state for VLV/CHV and G4x. `_intel_set_memory_cxsr()` writes platform-specific self-refresh/max-FIFO bits in `FW_BLC_SELF_VLV`, `FW_BLC_SELF`, `DSPFW3`, or `INSTPM`.
- Legacy i9xx paths use `i9xx_compute_watermarks()` only to mark pre/post update needs on CRTC state. Actual programming occurs in `pnv_update_wm()`, `i965_update_wm()`, `i9xx_update_wm()`, or `i845_update_wm()` using active CRTC, FIFO size, pixel rate, framebuffer format, and pessimistic or table-based latency.
- G4x and VLV/CHV paths compute raw per-plane watermarks, derive optimal pipe state, build an intermediate state safe for transition, and then program initial and post-vblank optimized values. VLV additionally recomputes and programs `DSPARB*` FIFO splits during atomic updates.
- ILK/SNB/IVB/HSW/BDW paths read latency from MCH registers, compute LP0 and LP1+ watermarks, validate against register and FIFO maxima, merge active pipes, choose DDB partitioning, disable affected low-power levels before writes, and finally update `WM0_PIPE*`, `WM*_LP*`, FBC, and partition registers.
- Hardware readout/sanitization paths (`*_wm_get_hw_state()`, `*_wm_sanitize()`, `ilk_wm_sanitize()`) reconstruct software state from inherited register values and then reprogram watermarks to match computed atomic state.

## Dependencies

The file depends on display MMIO helpers (`intel_de_*`), uncore access, DRM atomic helpers, display type/state definitions, memory/DRAM info, framebuffer helpers, watermark tracepoints, MCHBAR register definitions, VLV sideband/P-unit access, and register definitions from `i9xx_wm_regs.h`. It also calls common display helpers such as `intel_atomic_check()`, `intel_optimize_watermarks()`, `intel_wm_plane_visible()`, `intel_print_wm_latency()`, and platform predicates from `intel_display`.

## Integration points

- `display->funcs.wm` is populated here and consumed by the broader modeset/atomic commit path.
- Atomic checks receive per-CRTC watermark state updates through `compute_watermarks`; commit sequencing calls `initial_watermarks`, `optimize_watermarks`, and for VLV `atomic_update_watermarks`.
- `intel_set_memory_cxsr()` is externally visible through `i9xx_wm.h` so other display code can temporarily block CxSR before plane register updates.
- `ilk_wm_sanitize()` integrates with hardware readout and uses a synthetic internal atomic state to recompute inherited watermarks.
- The VLV/CHV path coordinates with P-unit power management registers for PM5 and DDR DVFS.

## Risks

- Watermark formulas are highly platform-specific; incorrect latency units, FIFO sizes, or register limits can cause underruns, flicker, hangs, or unnecessary power use.
- Transition watermarks must be safe for both old and new state. Bad intermediate computation can make atomic commits unsafe even when final watermarks are valid.
- CxSR/max-FIFO enabling interacts with plane register latching; enabling it too early or failing to disable it around updates risks stale plane state.
- VLV `DSPARB*` writes are protected by `uncore->lock`; changes around this code must preserve parallel-pipe serialization.
- Hardware inherited from firmware may be impossible to reverse-compute exactly; sanitation failures intentionally warn and leave BIOS settings untouched.

## Test/build signals

- Build coverage should include `CONFIG_DRM_I915` paths and platform conditionals that compile all callback tables and register macros.
- Runtime signals are DRM KMS debug lines for latency values, initial watermarks, invalid watermarks, P-unit timeout errors, CxSR state transitions, and warnings from validation paths.
- Atomic modeset tests should exercise plane visibility changes, mode changes, sprite/cursor updates, VLV FIFO repartitioning, FBC enablement, multi-pipe merges, and hardware readout/sanitize paths.
