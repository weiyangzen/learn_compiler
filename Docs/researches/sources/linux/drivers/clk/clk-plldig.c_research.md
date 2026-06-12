# Research: sources/linux/drivers/clk/clk-plldig.c

## Purpose
This driver models the LS1028A display PLLDIG block as a programmable pixel clock. It exposes one output clock named `dpclk`, derives its VCO either from a DT property or a default multiplier, and lets consumers request output frequencies by programming the RFDPHI1 divider.

## Important APIs/Data Structures
The central runtime object is `struct clk_plldig`, which stores the `clk_hw`, mapped registers, and resolved VCO frequency. Clock behavior is implemented by `plldig_enable()`, `plldig_disable()`, `plldig_recalc_rate()`, `plldig_determine_rate()`, `plldig_set_rate()`, and `plldig_init()`. The code relies on MMIO plus `readl_poll_timeout_atomic()` to wait for PLL lock.

## Control Flow
`plldig_clk_probe()` allocates state, maps the register resource, registers a single-parent clock, publishes it as an OF provider, optionally reads `fsl,vco-hz`, validates the VCO range, and calls `plldig_init()`. Initialization computes integer and optional fractional multiplication settings from the parent rate and writes PLLDV and PLLFD. Later rate changes only update the PHI1 divider, delay briefly, and poll the status register for a relock indication.

## Dependencies
The implementation depends on the platform bus, MMIO resources, common clock helpers, OF properties, `linux/bitfield.h`, and polling utilities from `linux/iopoll.h`. Parent clock resolution uses parent-data index 0 from device tree.

## Integration Points
The compatible string is `fsl,ls1028a-plldig`. Display or DPHY consumers request this clock through the OF provider and can use normal clk rate APIs to ask for a supported pixel frequency between 27 MHz and 600 MHz.

## Risks
The driver treats the VCO as immutable after probe, so any runtime requirement to retune the VCO is unsupported. Its enable/disable path only flips the SSCG bypass bit rather than modeling full PLL power sequencing, so correctness depends on the hardware block already being fundamentally configured. Rate rounding is simple divider-based rounding, which may not match display timing needs if a requested rate is sensitive to small error.

## Test/Build Signals
Build integration is straightforward through `module_platform_driver()` and one OF match entry. Runtime health is signaled by provider registration success and by the lock poll in `plldig_set_rate()` returning within one millisecond. The file has no explicit tests, so hardware validation is required for mode-setting accuracy.
