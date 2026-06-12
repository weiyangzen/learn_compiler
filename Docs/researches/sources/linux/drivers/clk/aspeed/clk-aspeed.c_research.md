# Research: sources/linux/drivers/clk/aspeed/clk-aspeed.c

## Purpose
Implements Aspeed AST2400/AST2500 BMC clock and reset support. It mixes early clock-provider initialization for core clocks with a platform driver that registers gated clocks, derived clocks, and a reset controller once the SCU device is available.

## Important APIs/Data Structures
- Global state: `aspeed_clk_lock`, `aspeed_clk_data`, `scu_base`.
- Static data:
  - `aspeed_gates[]` describing gate bit, reset bit, parent, and flags
  - Divider tables for AST2400/AST2500
  - `struct aspeed_clk_soc_data ast2400_data/ast2500_data`
- PLL helpers: `aspeed_ast2400_calc_pll()`, `aspeed_ast2500_calc_pll()`.
- Gate/reset ops: `aspeed_clk_is_enabled()`, `aspeed_clk_enable()`, `aspeed_clk_disable()`, `aspeed_reset_*()`, `aspeed_clk_hw_register_gate()`.
- Init/probe paths: `aspeed_cc_init()`, `aspeed_ast2400_cc()`, `aspeed_ast2500_cc()`, `aspeed_clk_probe()`.

## Control Flow
Early boot `CLK_OF_DECLARE_DRIVER` hooks map the SCU, allocate a `clk_hw_onecell_data`, prefill entries with `-EPROBE_DEFER`, derive foundational clocks (`clkin`, `hpll`, `ahb`, `apb`) from strap and PLL registers, and register the OF clock provider. Later, the platform probe acquires the same syscon regmap, registers a reset controller, picks SoC-specific divisor tables via OF match data, builds additional derived clocks (`uart`, `mpll`, `sd_extclk`, `mac`, `lhclk`, `bclk`, `eclk`), then iterates `aspeed_gates[]` to register gate clocks with implicit reset sequencing for gates that own reset bits.

## Dependencies
- Syscon/regmap access to the Aspeed SCU.
- Common clock framework fixed-rate, fixed-factor, gate, mux, and divider registration helpers.
- Reset-controller framework.
- DT binding enums from `dt-bindings/clock/aspeed-clock.h`.

## Integration Points
- Exposes a onecell OF clock provider for AST2400/AST2500 SCU nodes.
- Registers a reset controller covering SCU reset bits across two reset registers.
- Gate enable logic coordinates reset assertion/deassertion around clock enable for IP blocks that require it.

## Risks
- The driver uses global mutable state for the clock-data array and SCU base, which assumes a single matching SCU instance.
- Some `clk_hw_register_*` calls pass `NULL` as the device, which matches early boot usage but complicates lifecycle assumptions.
- There is an explicit TODO for unmodeled clocks and parent data, so the exported topology is incomplete.

## Test/Build Signals
- Build signal is successful compile against regmap/syscon, reset-controller, and the dt-binding enums.
- Runtime signals include `CLK_OF_DECLARE` provider registration, platform probe success, and correct reset-aware enable sequencing for gate clocks.
