# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh7110-sys.c

## Purpose
This file is the main JH7110 system clock driver. It defines the large SoC-wide clock tree, handles fallback versus external PLL providers, publishes the core clock provider, and creates the system reset auxiliary device.

## Important APIs/Data Structures
`jh7110_sysclk_data[]` is the main topology table. `struct jh71x0_clk_priv` stores the register-backed clocks, optional fallback PLL hardware pointers, and a PLL0 notifier state. `jh7110_reset_controller_register()` is implemented here and reused by the AON/STG/ISP/VOUT drivers.

## Control Flow
Probe allocates the private block, maps registers, tries to acquire `pll0_out`, `pll1_out`, and `pll2_out` from DT, and falls back to fixed-factor local clocks if they are missing. If a real `pll0_out` exists, it registers a notifier that temporarily switches `cpu_root` to `osc` during PLL0 rate changes. The probe then registers every local clock, publishes the OF provider, and registers `rst-sys`.

## Dependencies
It depends on the shared JH71X0 helper, the auxiliary bus, the StarFive reset auxiliary-device definitions from `<soc/starfive/reset-starfive-jh71x0.h>`, the JH7110 CRG binding header, and the common clock framework.

## Integration Points
The file binds to `starfive,jh7110-syscrg` and is built in. It exports many top-level firmware names that downstream AON/STG/ISP/VOUT drivers consume. It also acts as the reset-controller factory for the entire JH7110 CRG split.

## Risks
This file carries the most integration risk in the StarFive subset. It multiplexes fallback PLL behavior, notifier-based CPU-parent switching, a very large static topology, and reset auxiliary-device publication. A mistake in parent mapping or notifier sequencing can affect CPU stability or downstream domain probes.

## Test/Build Signals
Important signals are successful built-in probe, correct behavior both with real PLL providers and with fixed-factor fallbacks, proper notifier-driven CPU parent switching during PLL0 rate changes, and successful creation of the `rst-sys` auxiliary reset device.
