# Research: sources/linux/drivers/clk/at91/pmc.h

## Purpose
This header is the internal contract for the AT91 clock subsystem. It defines the shared data structures, layout descriptors, helper macros, and function prototypes that let SoC-specific setup files and generic clock implementations cooperate.

## Important APIs/Data Structures
- `struct pmc_data` is the provider-side clock table, split into `chws`, `shws`, `phws`, `ghws`, and `pchws` with a shared flexible `hwtable`.
- `struct clk_range`, `struct clk_master_layout`, `struct clk_master_characteristics`, `struct clk_pll_layout`, `struct clk_pll_characteristics`, `struct clk_programmable_layout`, and `struct clk_pcr_layout` encode the per-hardware register semantics consumed by the generic drivers.
- `struct at91_clk_pms` is the shared suspend/resume snapshot structure for rate, parent-rate, status, and parent index.
- Helper macros `nck()`, `ndck()`, `PMC_INIT_TABLE()`, and `PMC_FILL_TABLE()` simplify SoC clock-table sizing and mux-table construction.
- The header prototypes every exported AT91 clock constructor used across this directory.

## Control Flow
This file does not execute code itself, but it shapes the control flow of the whole subsystem. SoC setup files instantiate layout/characteristic objects from these definitions, generic drivers consume them during registration and runtime operations, and the PMC provider uses `struct pmc_data` sizing rules from this header.

## Dependencies
- Linux regmap, spinlock, IO, and irqdomain definitions.
- Clock/PMC constants from `dt-bindings/clock/at91.h`.
- The actual implementations spread across `pmc.c` and the various `clk-*.c` translation units.

## Integration Points
- Included by nearly every source file in `drivers/clk/at91`.
- Provides the stable API between SoC description files (`sam9x60.c`, `sam9x7.c`, `sama5d2.c`, older sam9 files) and generic clock engines (`clk-master.c`, `clk-pll.c`, `clk-generated.c`, and others).
- The mux-table helper macros are used directly in `sam9x7.c` to build generated-clock selector tables.

## Risks
- This header is coupling-heavy: changing a layout field, characteristic meaning, or constructor prototype can ripple across many translation units.
- Several structures encode hardware semantics implicitly, so wrong field interpretation causes valid-looking code to misprogram registers.
- `struct pmc_data` indexing rules are critical for provider correctness; any mismatch between allocation sizes and populated IDs manifests as runtime lookup bugs.

## Test/Build Signals
- Build signal: because this header sits at the center of the AT91 clock subsystem, compilation failures here tend to expose integration drift quickly.
- API signal: constructor declarations here define the supported clock-building surface for both SoC setup files and legacy DT compatibility code.
- Maintenance signal: exported layout instances and helper macros are strong indicators of which hardware families the subsystem still supports.
