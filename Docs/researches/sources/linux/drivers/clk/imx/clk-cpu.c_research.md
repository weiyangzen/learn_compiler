# Research: sources/linux/drivers/clk/imx/clk-cpu.c

## Purpose
Provides a CPU clock wrapper that coordinates a PLL, bypass/step mux, and divider so CPU frequency changes can be performed safely without glitching the active core clock.

## Important APIs/Data Structures
`struct clk_cpu` stores references to the divider, mux, PLL, and step clock. The exported constructor `imx_clk_hw_cpu()` publishes a single logical CPU clock with `clk_cpu_ops`.

## Control Flow
Rate queries return the current divider output. `determine_rate` delegates to `clk_round_rate()` on the PLL, and `set_rate` switches the mux to the step/bypass clock, reprograms the PLL, switches back to the PLL parent, then forces the divider to the requested rate.

## Dependencies
Depends on generic `struct clk` consumer APIs in addition to the provider interface because it actively manipulates sibling clocks. It is serialized by the common clock framework rather than a local spinlock.

## Integration Points
Used by i.MX SoC clock trees where CPU frequency changes require a temporary parent switch. The registered CPU clock can then be exposed as a normal provider entry to cpufreq or other consumers.

## Risks
The rollback path only restores the mux to the PLL if `clk_set_rate(cpu->pll, rate)` fails; it does not roll back divider changes because those happen last. The code assumes the divider can always be driven to the same target rate as the PLL-derived CPU clock.

## Test/Build Signals
Exported GPL symbol is the build signal. Runtime validation is safe CPU frequency switching without hangs during the temporary bypass-parent window.
