# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh7100.c

## Purpose
This file is the main JH7100 clock generator driver. It defines the SoC-wide clock tree for CPU, buses, media, storage, Ethernet, USB, and peripheral domains, then registers it as an early built-in provider.

## Important APIs/Data Structures
`jh7100_clk_data[]` is the main static topology table. Runtime objects are `struct jh71x0_clk_priv`, `struct jh71x0_clk`, and the extra `priv->pll[]` fixed-factor outputs used as local PLL sources. `jh7100_clk_get()` handles the split between regular register-backed clocks and the three synthetic PLL outputs.

## Control Flow
`clk_starfive_jh7100_probe()` allocates the private block, maps registers, registers three fixed-factor PLL outputs, then iterates through all local clock descriptors. For each descriptor it resolves parent references to local clocks, PLL outputs, or firmware names such as `osc_sys` and `gmac_rmii_ref`. After registration it publishes the hardware provider. The driver is built in with `builtin_platform_driver_probe()`.

## Dependencies
It depends on the JH71X0 helper implementation, the JH7100 DT binding header, and the common clock framework. PLL outputs are local fixed-factor clocks, not a separate driver dependency in this file.

## Integration Points
The OF compatible is `starfive,jh7100-clkgen`. Consumers request clocks through the onecell provider using JH7100 binding IDs, while subtrees like the audio driver consume exported parents such as `audio_src`.

## Risks
This file encodes a very large parent graph directly in one table. Parent-ID mistakes or missing external firmware names can affect major SoC domains. Because several clocks are marked `CLK_IS_CRITICAL`, incorrect gating behavior can become a boot-time failure rather than a recoverable bug.

## Test/Build Signals
Useful signals are successful built-in probe, correct registration of fixed-factor PLL outputs plus all register-backed clocks, and successful clock lookups across CPU, GMAC, SDIO, and media domains.
