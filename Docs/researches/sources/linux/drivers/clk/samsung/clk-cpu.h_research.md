# Research: sources/linux/drivers/clk/samsung/clk-cpu.h

## Purpose

This header defines the public configuration contract for the Samsung CPU clock helper in `clk-cpu.c`. It does not implement behavior itself; instead, it gives SoC-specific clock drivers the flags, layout selector, and divider-table structure needed to describe a CPU clock domain to the generic registration code.

## Important APIs and Data Structures

- `CLK_CPU_HAS_DIV1`: marks CPU-clock implementations that have a second divider register to program during transitions.
- `CLK_CPU_NEEDS_DEBUG_ALT_DIV`: requests special safe-divider handling for debug/ATB-related clocks while the alternate parent is active.
- `enum exynos_cpuclk_layout`:
  - `CPUCLK_LAYOUT_E4210`
  - `CPUCLK_LAYOUT_E5433`
  - `CPUCLK_LAYOUT_E850_CL0`
  - `CPUCLK_LAYOUT_E850_CL1`
  This enum is the selector used by `clk-cpu.c` to pick register offsets and transition callbacks.
- `struct exynos_cpuclk_cfg_data`: one rate-table row, mapping a primary-parent rate in kHz to `div0` and `div1` register values.

## Control Flow

This header participates in control flow indirectly. A SoC clock driver builds an array of `struct exynos_cpuclk_cfg_data` entries and a `struct samsung_cpu_clock` descriptor that references one of the `exynos_cpuclk_layout` enum values plus the relevant flags. `clk-cpu.c` consumes those values to choose a chip implementation, search for a matching `prate`, and program the corresponding divider registers around parent PLL rate transitions.

## Dependencies

- Relies on `BIT()` being available through the broader kernel include environment.
- Its types are consumed by `clk-cpu.c` and by Samsung SoC clock-description files that instantiate CPU clock descriptors.
- The comments explicitly assume Samsung CPU clock domains use parent-rate-in-kHz configuration tables and optional DIV1 support.

## Integration Points

- Acts as the shared interface between SoC-specific CMU description files and the generic CPU clock implementation.
- The `struct exynos_cpuclk_cfg_data` array is expected to be embedded in or referenced by Samsung-specific `struct samsung_cpu_clock` descriptors defined elsewhere.
- The enum values must stay synchronized with the `exynos_clkcpu_chips[]` dispatch table in `clk-cpu.c`; adding a layout here without implementing it there would break registration.

## Risks

- The header is small, but it encodes behavioral meaning. Changing flag semantics or enum ordering has cross-file consequences.
- `prate` is documented as kHz. Callers that supply Hz values will fail exact-match lookup in the implementation.
- `div1` is present unconditionally in the structure even for layouts that do not use it, so callers must know from the chosen flags/layout whether it is meaningful.

## Test/Build Signals

- Build signal is mainly compile-time compatibility with `clk-cpu.c` and any SoC files that include this header.
- There are no inline checks or static assertions, so enum/flag drift would show up through runtime behavior or compile failures in dependent code rather than through this header itself.
