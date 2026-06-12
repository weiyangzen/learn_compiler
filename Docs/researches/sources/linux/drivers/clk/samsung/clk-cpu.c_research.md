# Research: sources/linux/drivers/clk/samsung/clk-cpu.c

## Purpose

This file implements Samsung Exynos CPU clock handling on top of the Common Clock Framework. Unlike the ARTPEC files, it is behavioral rather than declarative. It registers a synthetic CPU clock whose output rate follows a parent PLL, and it coordinates safe parent-rate transitions by temporarily switching the CPU domain onto an alternate parent and programming domain dividers during the handoff.

## Important APIs and Data Structures

- `struct exynos_cpuclk`: runtime state for one CPU clock, including the CCF `clk_hw`, alternate parent, register base, divider configuration table, notifier block, flags, and chip layout hooks.
- `struct exynos_cpuclk_regs`: register offsets for mux and divider control/status registers. There are layout variants for Exynos4210, Exynos5433, and Exynos850 clusters.
- `struct exynos_cpuclk_chip`: binds a register layout with `pre_rate_cb` and `post_rate_cb` implementations.
- `exynos_clkcpu_chips[]`: static dispatch table selecting the transition algorithm by `enum exynos_cpuclk_layout`.
- Transition helpers:
  - `wait_until_divider_stable()`
  - `wait_until_mux_stable()`
  - `exynos_set_safe_div()`
  - `exynos850_alt_parent_set_max_rate()`
- CCF-facing callbacks:
  - `exynos_cpuclk_determine_rate()`
  - `exynos_cpuclk_recalc_rate()`
  - notifier callback `exynos_cpuclk_notifier_cb()`
- Registration entry points:
  - `exynos_register_cpu_clock()`
  - exported init helper `samsung_clk_register_cpu()`

## Control Flow

Registration begins when platform clock code calls `samsung_clk_register_cpu(ctx, list, nr_clk)`. That loops over `struct samsung_cpu_clock` descriptors and calls `exynos_register_cpu_clock()` for each one. Registration resolves the main parent and alternate parent from the provider lookup table, allocates `struct exynos_cpuclk`, attaches the appropriate chip/layout descriptor, registers a notifier on the main parent clock, copies the configuration table, and finally registers the CPU clock's `clk_hw`.

Runtime rate changes are driven by the parent clock, not by a custom `set_rate` op on the CPU clock itself. `exynos_cpuclk_determine_rate()` simply forwards rate selection to the current parent. When the parent begins a rate transition, the notifier receives `PRE_RATE_CHANGE`. The layout-specific pre-change callback finds the matching divider configuration for the target parent rate, optionally reduces alternate-parent speed or programs safe dividers, switches the CPU mux to the alternate parent, and then writes CPU-domain dividers. On `POST_RATE_CHANGE`, the layout-specific callback switches back to the main PLL parent and restores any temporary divider or alternate-parent adjustments.

Three implementations exist:

- Exynos4210/related: uses separate mux status/select registers and optional DIV1 handling, with a debug-clock workaround flag.
- Exynos5433: similar handoff model, but a simpler mux bit layout.
- Exynos850: special because CPU speed is not divided in the local block; instead, the helper rate-limits the alternate parent through an upstream divider and updates four local divider registers individually.

## Dependencies

- Linux clock framework and notifier infrastructure from `<linux/clk.h>` and `<linux/clk-provider.h>`.
- Low-level MMIO and timing helpers: `readl()`, `writel()`, `udelay()`, jiffies-based timeout helpers.
- Samsung clock framework types from `clk.h`, especially `struct samsung_clk_provider` and `struct samsung_cpu_clock`.
- Public configuration layout and flags from `clk-cpu.h`.

## Integration Points

- Used by Samsung platform clock drivers that populate `struct samsung_cpu_clock` tables and call `samsung_clk_register_cpu()`.
- Depends on provider lookup IDs for both the primary parent and alternate parent already being registered in `ctx->clk_data.hws`.
- Integrates with CCF via a parent-clock notifier instead of direct clock ops for transitions, so parent PLL drivers must generate the normal rate-change notifications.
- The `CLK_CPU_HAS_DIV1` and `CLK_CPU_NEEDS_DEBUG_ALT_DIV` flags alter transition behavior and are part of the contract between SoC-specific descriptors and this generic implementation.

## Risks

- Configuration lookup is by exact parent rate match in kHz-to-Hz form. Missing or unsorted tables cause `-EINVAL` during transitions.
- Timeout handling only logs errors. If hardware never stabilizes, the file does not attempt rollback or hard failure beyond notifier error propagation.
- Alternate-parent assumptions are platform-specific. If the supplied alternate parent does not behave as expected, the safe-switch logic can still produce transient overspeed or stalled clocks.
- Exynos850 logic walks parent relationships dynamically to find the upstream divider controlling the alternate path; topology mismatches break that path at runtime.
- Registration copies only the nonzero rate entries from the configuration table. Callers must still provide a zero-terminated list or the loop will walk past valid memory.

## Test/Build Signals

- There are no dedicated self-tests. Primary build signal is successful kernel compilation against the expected Samsung clock framework structures.
- Runtime signals include successful notifier registration, absence of divider/mux timeout messages, and successful CPU frequency transitions.
- The file emits explicit `pr_err()` messages for invalid parents, notifier registration failures, CPU clock registration failures, and mux/divider stabilization timeouts, which are the main direct diagnostics present in the implementation.
