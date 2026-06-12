# Research: sources/linux/drivers/clk/sunxi/clk-simple-gates.c

## Purpose
This file implements a generic legacy gate-clock provider for SUNXI DT nodes whose register block is just a flat array of gate bits indexed by `clock-indices`.

## Important APIs/Data Structures
- `sunxi_simple_gates_setup()` maps the register block, allocates `struct clk_onecell_data`, registers one gate clock per `clock-indices` entry, and optionally enables a protected subset immediately.
- `sunxi_simple_gates_init()` is the plain wrapper with no protected clocks.
- `sun4i_a10_ahb_critical_clocks[]` and `sun4i_a10_dram_critical_clocks[]` identify clocks that must stay enabled.
- Numerous `CLK_OF_DECLARE` bindings reuse the same setup function for different compatible strings.

## Control Flow
- The setup function maps registers, determines the parent clock name, sizes the onecell array from the highest `clock-indices` value, then iterates all indices to register gate clocks at `reg + 4 * (index / 32)` and bit `index % 32`.
- Any indices listed in the protected array are immediately `clk_prepare_enable()`d after registration.
- Finally the onecell provider is published through `of_clk_add_provider()`.

## Dependencies
- Linux clock/provider, MMIO, OF, OF-address, slab, and spinlock helpers.

## Integration Points
- Supports many legacy DT compatibles across A10/A13/A20/A23/A31/A33/A80 families.
- Exports onecell providers consumed by legacy peripherals expecting gate-only clock nodes.

## Risks
- Array sizing is based on the highest index, not the number of entries, so sparse index sets allocate larger tables.
- Protected clocks are enabled eagerly and never explicitly released, which is intentional for critical paths but easy to overlook.
- Gate registration failures are tolerated with `WARN_ON(true)` and continued iteration, so a provider can come up partially populated.

## Test/Build Signals
- Build signal is successful compilation and early OF declaration generation.
- Runtime signals are successful onecell provider registration and correct always-on behavior for the protected AHB/DRAM gates.
