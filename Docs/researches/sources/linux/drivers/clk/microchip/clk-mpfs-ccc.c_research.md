# Research: sources/linux/drivers/clk/microchip/clk-mpfs-ccc.c

## Purpose
This file implements the Microchip PolarFire SoC Clock Conditioning Circuitry provider for the fabric CCC blocks. It publishes two PLL roots, each with two selectable reference inputs and four post-divided output clocks, using register windows supplied as platform resources.

## Important APIs/Data Structures
The top-level runtime container is `struct mpfs_ccc_data`, which owns the per-resource base pointers and a `clk_hw_onecell_data` export table. `struct mpfs_ccc_pll_hw_clock` describes each fabric PLL, while `struct mpfs_ccc_out_hw_clock` wraps generic `clk_divider` instances for the post-divided outputs. Static arrays `mpfs_ccc_pll_clks[]`, `mpfs_ccc_pll0out_clks[]`, and `mpfs_ccc_pll1out_clks[]` encode the whole topology.

## Control Flow
`mpfs_ccc_probe()` allocates the onecell container, maps the two CCC resource regions, and then calls `mpfs_ccc_register_plls()`. Each PLL registration builds a name derived from the DT node, binds its parent references, registers the PLL root clock, stores it in the export table, and immediately registers its four outputs through `mpfs_ccc_register_outputs()`. Finally the driver registers an OF clock provider for `microchip,mpfs-ccc`.

## Dependencies
The driver depends on the common clock framework, platform MMIO mapping, the MPFS DT binding header for clock IDs, and standard divider helpers. It uses a global spinlock `mpfs_ccc_lock` because two output dividers share the same hardware registers and need serialized updates.

## Integration Points
Device tree nodes with compatible `microchip,mpfs-ccc` supply the resources and expose the clocks to fabric consumers. Parent names like `pll0_ref0`, `pll0_ref1`, `pll1_ref0`, and `pll1_ref1` tie the driver to board- or SoC-level input clocks. The exported IDs line up with `microchip,mpfs-clock.h`.

## Risks
The probe path assumes exactly two CCC resource windows and a fixed sparse ID layout; the comment in probe notes that adding more clock types such as DLLs would require revisiting the packing logic. The PLL rate calculation reads current register state only, so firmware-programmed invalid divisors could cause nonsensical derived rates. Because names are synthesized from the OF node, DTS naming changes can also affect debug visibility and consumer expectations.

## Test/Build Signals
Build signals include successful compilation against the MPFS binding header and registration of the `core_initcall` platform driver. Runtime validation should confirm probe success, correct publication of the two PLL roots plus eight outputs, and sensible post-divider behavior when fabric clock consumers request or inspect rates. Debugging usually happens through `clk_summary` and DT consumer bring-up rather than through dedicated tests.
