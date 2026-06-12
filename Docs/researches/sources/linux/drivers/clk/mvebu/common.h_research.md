# Research: sources/linux/drivers/clk/mvebu/common.h

## Purpose
- Declares the shared MVEBU clock-description interfaces for root clocks, gating clocks, and SSCG correction.

## Important APIs/Data Structures
- `struct coreclk_ratio` names one derived clock ID.
- `struct coreclk_soc_desc` provides callback hooks for TCLK, CPUCLK, derived ratios, optional REFCLK, and optional SSCG handling.
- `struct clk_gating_soc_desc` describes one gateable peripheral clock.
- Declares `mvebu_coreclk_setup()`, `mvebu_clk_gating_setup()`, and `kirkwood_fix_sscg_deviation()`.

## Control Flow
- Interface-only header; its main role is to define the callback contract consumed by SoC-specific descriptor files and implemented in `common.c`.

## Dependencies
- Includes `linux/kernel.h` and forward-declares `struct device_node`.

## Integration Points
- Shared by all the Armada and Dove root/gating clock description files plus `clk-corediv.c`.

## Risks
- The callback contract is flexible but weakly typed around hardware semantics; incorrect SoC descriptors can compile while producing invalid rates.

## Test/Build Signals
- Build signal: central header for most MVEBU clock frontends.
