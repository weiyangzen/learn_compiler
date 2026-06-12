# Research: sources/linux/arch/mips/lantiq/clk.c

## Purpose
- Provides the generic Lantiq clock wrapper layer that exposes static CPU/FPI/IO/PPE clocks, common rate helpers, and early timer-frequency setup.

## Important APIs/Data Structures
- `struct clk cpu_clk_generic[4]` stores the platform's fixed clock objects for CPU, FPI, IO, and PPE domains.
- Exported accessors and helpers include `clkdev_add_static()`, `clk_get_cpu()`, `clk_get_fpi()`, `clk_get_io()`, `clk_get_ppe()`, `clk_get_rate()`, `clk_set_rate()`, `clk_round_rate()`, `clk_enable()`, `clk_disable()`, `clk_activate()`, and `clk_deactivate()`.
- `plat_time_init()` is the key platform hook that finalizes SoC init and programs `mips_hpt_frequency`.

## Control Flow
- SoC-specific init code calls `clkdev_add_static()` to seed the four generic clocks with fixed rates discovered from hardware.
- Generic clock API calls either return cached `clk->rate` values or delegate to per-clock callbacks such as `get_rate`, `enable`, or `activate`.
- `plat_time_init()` first runs `ltq_soc_init()`, then derives the MIPS high-precision timer frequency from the CPU clock and the hardware counter resolution returned by `rdhwr $3`.

## Dependencies
- Depends on the local `clk.h` structure definition and on `prom.h`/`lantiq_soc.h` for SoC initialization and register helpers.
- Integrates with the Linux common clock consumer API only through the older `struct clk`/`clkdev` model rather than the modern CCF provider framework.

## Integration Points
- Acts as the shared clock utility layer used by both Falcon and XWAY `ltq_soc_init()` implementations.
- Supplies `mips_hpt_frequency`, which affects delay loops, scheduler timekeeping, and timer interrupt cadence on the entire platform.

## Risks
- Bad fixed-rate values or an incorrect counter-resolution assumption skew system time and every consumer clock derived from these helpers.
- The file returns success for some unsupported operations such as `clk_set_parent()`, so callers may get a false sense that a topology change actually happened.

## Test/Build Signals
- Runtime logging includes the printed CPU clock in MHz from `plat_time_init()`.
- Validation signals are correct timer behavior, sane `clk_get_rate()` values for platform devices, and successful boot without time drift.
