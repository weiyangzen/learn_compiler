# Research: sources/linux/drivers/clk/bcm/clk-bcm63xx-gate.c

## Purpose
This driver is the generic gate-clock provider for multiple Broadcom BCM63xx MIPS-based SoCs. It uses per-SoC static tables to expose named clock gates from one MMIO register block.

## Important APIs/data structures
- `struct clk_bcm63xx_table_entry`: one exported gate clock, with name, bit position, and flags such as `CLK_IS_CRITICAL`.
- `struct clk_bcm63xx_hw`: owns the mapped register block, spinlock, and sparse onecell clock array.
- Static per-SoC tables like `bcm3368_clocks[]`, `bcm6318_clocks[]`, `bcm6318_ubus_clocks[]`, `bcm6328_clocks[]`, `bcm6358_clocks[]`, `bcm6362_clocks[]`, `bcm6368_clocks[]`, and `bcm63268_clocks[]`.
- `clk_bcm63xx_probe()` and `clk_bcm63xx_remove()`.

## Control flow
Probe obtains the correct descriptor table from the OF match data, computes the highest bit index in that table, allocates a onecell provider large enough to cover the sparse bit space, maps the register resource, and registers a gate clock for each entry using big-endian gate semantics. It stores each gate clock in the array slot matching the hardware bit number and finally publishes the provider. On failure or removal, it unregisters all successfully created gates and removes the provider.

## Dependencies
- Common clock framework gate registration APIs.
- Platform-driver infrastructure and MMIO mapping.
- DT binding bit indices from the various `bcm63xx` clock binding headers included at the top of the file.

## Integration points
- One driver services many SoCs by selecting a different static table through the DT compatible string.
- The exported clock indices intentionally mirror raw hardware bit positions, which keeps bindings simple but makes the onecell array sparse.
- Critical flags in the descriptor tables protect essential clocks such as MIPS or SDR clocks from being disabled by generic clock cleanup.

## Risks
- Table mistakes are easy to make because the driver logic is generic and trusts the descriptor data completely.
- Sparse bit-index storage means accidental binding changes can waste slots or misalign consumers without obvious compile-time errors.
- Big-endian gate semantics are encoded in the registration flags, so reusing this driver on incompatible register layouts would fail silently.

## Test/build signals
- Build signal: one implementation must compile cleanly against all included binding headers and the common clock API.
- Probe signal: the DT compatible should select the expected table and publish a onecell provider covering that table's highest bit.
- Functional signal: enabling or disabling named gates should affect the correct hardware bits, while critical clocks remain protected from disable paths.
