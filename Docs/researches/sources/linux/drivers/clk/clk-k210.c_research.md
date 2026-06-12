# Research: sources/linux/drivers/clk/clk-k210.c

## Purpose
Implements the Kendryte K210 system clock tree, including three PLLs, the top-level ACLK selector/divider, and all named peripheral clocks described by the K210 sysctl register block. It also exposes an early-init helper to bring PLL1 up before the full CCF provider is registered.

## Important APIs/data structures
- `struct k210_clk_cfg`: per-clock register metadata for gate, divider, and mux fields.
- `struct k210_pll`: runtime PLL object with control/lock registers and lock-bit geometry.
- `struct k210_sysclk`: top-level provider state with MMIO base, spinlock, PLLs, `aclk`, and all child clocks.
- Operation sets:
  `k210_pll_ops`, `k210_pll2_ops`, `k210_aclk_ops`, `k210_clk_ops`, and `k210_clk_mux_ops`.
- Entry points:
  `k210_clk_init()` via `CLK_OF_DECLARE`,
  `k210_clk_early_init()` for early memory/AI SRAM enablement.

## Control flow
- `k210_clk_init()` allocates provider state, maps the parent sysctl registers, registers PLL0/1/2, registers the top-level `aclk`, then registers each leaf clock according to hard-coded parentage rules.
- PLL enablement is carefully sequenced:
  `k210_pll_enable_hw()` may temporarily reparent ACLK away from PLL0, writes factor fields from `k210_plls_cfg[]`, pulses reset with SDK-derived NOP timing, waits for lock bits in `k210_pll_wait_for_lock()`, clears bypass, enables output, and restores ACLK parent if needed.
- PLL disable bypasses output first, then powers down to keep downstream consumers alive.
- PLL2 alone supports reparenting among `in0`, `pll0`, and `pll1`.
- `aclk` selects between `in0` and `pll0`, and when sourced from PLL0 applies a power-of-two divider field.
- Generic child clocks combine optional gate, optional divider, and optional mux behavior:
  enable/disable flip gate bits,
  parent switching toggles mux bits,
  rate calculation interprets divider fields according to `enum k210_clk_div_type`.
- After all registrations succeed, the file publishes a custom onecell provider that returns `ksc->clks[idx].hw`.
- `k210_clk_early_init()` is a reduced path that forces ACLK onto PLL0 and enables PLL1 so AI SRAM is usable before full registration.

## Dependencies
- Common clock framework.
- K210 sysctl register definitions from `soc/canaan/k210-sysctl.h`.
- DT clock bindings for logical clock IDs.
- Raw MMIO, spinlocks, and delay primitives.

## Integration points
- Provides all K210 SoC clocks from a single DT clock-provider node.
- Uses parent-data indices for the external input clock and direct `clk_hw` references for internal parents.
- Marks CPU and SRAM-related clocks critical so the common clock core will not gate them away.

## Risks
- PLL lock wait is open-ended; hardware lock failure can hang boot.
- The tree description is almost entirely hard-coded in C arrays and registration helpers, so any SoC variant drift requires source edits.
- Early-init and full-init both manipulate PLL state; ordering assumptions must stay consistent with board startup flow.
- Some code quality issues are visible in-source, such as duplicated `K210_PLL_PWRD` definition and a suspicious `reg &= K210_ACLK_SEL` clear path, so maintainers should treat bit manipulations carefully.

## Test/build signals
- Boot-critical early provider via `CLK_OF_DECLARE`.
- No dedicated tests in this subset; signal comes from explicit internal comments, critical-clock marking, and deterministic register programming logic.
