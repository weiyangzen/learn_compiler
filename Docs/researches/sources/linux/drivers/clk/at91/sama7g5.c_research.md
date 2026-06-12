# Research: sources/linux/drivers/clk/at91/sama7g5.c

## Purpose
This file defines the SAMA7G5 PMC clock topology and registers it during early boot. It provides the SoC-specific descriptor tables and setup logic for PLLs, master clocks, programmable outputs, peripheral clocks, and generated clocks.

## Important APIs/data structures
- `sama7g5_plls[][PLL_COMPID_MAX]`: descriptor matrix for CPU, SYS, DDR, IMG, BAUD, AUDIO, and ETH PLL families.
- `sama7g5_mckx[]`: master clock descriptors covering `mck0` through `mck4`, including extra parents, mux encodings, critical flags, and exported PMC IDs.
- `sama7g5_systemck[]`, `sama7g5_periphck[]`, and `sama7g5_gck[]`: declarative tables for system, peripheral, and generated clocks.
- Clock layout objects for fractional PLLs, divider PLLs, the master clock, programmable clocks, and the peripheral control register layout.
- `sama7g5_pmc_setup()`: the top-level early registration path.

## Control flow
The setup routine obtains the slow-clock and crystal providers, maps the PMC node, allocates `pmc_data`, and creates temporary mux-table storage. It registers the main RC clock, the main oscillator, and `mainck`, then iterates the PLL table to register fractional cores and divider outputs. After building `mck0` from the CPU PLL, it loops across the extra master clocks, synthesizing mux tables from the descriptor metadata. It registers UTMI, creates eight programmable clocks, publishes system clocks, then registers all peripheral clocks and generated clocks with their allowed ranges and optional changeable parents. The finished tree is exported with `of_clk_add_hw_provider()`.

## Dependencies
- Shared AT91 PMC helper code from `pmc.h`.
- The common clock framework, regmap/syscon helpers, and DT parent lookups.
- `dt-bindings/clock/at91.h` for exported clock indices.
- Prior providers for `td_slck`, `md_slck`, and `main_xtal`.

## Integration points
- Supplies the `microchip,sama7g5-pmc` provider used by platform devices throughout the SoC.
- Encodes policy decisions like keeping CPU, SYS, and DDR clock branches critical and allowing rate propagation for selected generated clocks such as SDMMC, I2SMCC, and SPDIF.
- Connects several subsystems to specialized PLL domains, for example audio consumers to `audiopll_*` and GMAC consumers to `ethpll_*`.

## Risks
- The tree depends on many inter-table references by numeric enum and mux value, so descriptor drift is a major maintenance hazard.
- Temporary mux-table allocations and cleanup need to stay aligned with the registration loops.
- Early-boot availability matters because some clocks are used by timer or console-adjacent hardware before platform drivers fully probe.

## Test/build signals
- Build signal: shared helper prototypes and PMC binding IDs must stay consistent with this descriptor-heavy source.
- Boot signal: the `microchip,sama7g5-pmc` provider should come up without missing slow-clock or crystal parents.
- Runtime signal: constrained generated clocks, especially for GMAC, SDMMC, CAN, CSI, and audio peripherals, should honor the encoded parent and range restrictions.
