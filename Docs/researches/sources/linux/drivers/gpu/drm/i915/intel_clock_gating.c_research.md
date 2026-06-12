# Research: sources/linux/drivers/gpu/drm/i915/intel_clock_gating.c

## Purpose
This file programs platform-specific clock-gating and display/GT workaround registers during i915 initialization. It selects a per-platform hook table and writes the hardware registers needed to enable safe power-saving behavior while avoiding known rendering, display, FBC, PSR, and interrupt issues.

## Important APIs/Data Structures
- `struct drm_i915_clock_gating_funcs` stores the platform `init_clock_gating` callback.
- Platform init functions include `dg2_init_clock_gating()`, `gen9_init_clock_gating()`, `bxt_init_clock_gating()`, `glk_init_clock_gating()`, `cfl_init_clock_gating()`, `kbl_init_clock_gating()`, `skl_init_clock_gating()`, `bdw_init_clock_gating()`, `hsw_init_clock_gating()`, `ivb_init_clock_gating()`, `vlv_init_clock_gating()`, `chv_init_clock_gating()`, `gen6_init_clock_gating()`, `ilk_init_clock_gating()`, and older generation helpers.
- Shared helpers: `g4x_disable_trickle_feed()`, `gen6_check_mch_setup()`, `gen8_set_l3sqc_credits()`.
- Public entry points: `intel_clock_gating_hooks_init()` and `intel_clock_gating_init()`.

## Control Flow
Driver setup calls `intel_clock_gating_hooks_init()`, which selects a static callback table based on platform and graphics version. Later `intel_clock_gating_init()` invokes the chosen callback. Each callback performs ordered register reads, writes, and read-modify-writes through uncore helpers, often composing common generation setup with platform-specific workarounds.

## Dependencies
- Register definitions from i915, GT, display, GMD interrupt/misc, and MCHBAR headers.
- Platform predicates such as `IS_DG2()`, `IS_SKYLAKE()`, `GRAPHICS_VER()`, and stepping checks.
- Uncore MMIO access helpers and GT multicast register access.
- Display structures, pipe iteration, and PCH clock-gating setup.
- `intel_mchbar_regs.h` for MCH setup validation.

## Integration Points
- Called during device initialization after platform information is available.
- Display FBC, PSR, backlight PWM, DSI timeout, and PCH setup depend on the programmed workarounds.
- GT workarounds overlap with context and batchbuffer workaround programming performed elsewhere.
- `i915->clock_gating_funcs` is the handoff between platform detection and execution.

## Risks
- Register programming is highly platform- and stepping-specific; applying a workaround to the wrong platform can regress power or functionality.
- Some writes must preserve masked fields or follow timing/readback requirements, such as L3 SQC credit programming.
- Initialization order matters because platform hooks rely on uncore, display, and PCH state being ready enough for MMIO.
- Missing a newer platform falls back to no-op clock gating, which is safe for bring-up but may leave workarounds unapplied.

## Test/Build Signals
- `drm_dbg_kms()` reports no-op hook use and suspicious MCH setup values.
- The platform callback table is compile-time static, so missing function names fail the build.
- Hardware validation is mostly runtime and platform dependent; no local selftest is included in this file.
