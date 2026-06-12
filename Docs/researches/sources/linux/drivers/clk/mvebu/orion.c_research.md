# Research: sources/linux/drivers/clk/mvebu/orion.c

## Purpose
Handles early core-clock registration for several Orion-era Marvell SoCs by translating each chip's SAR layout into CPU, TCLK, and DDR clock relationships.

## Important APIs/Data Structures
- `struct coreclk_ratio orion_coreclk_ratios[]` exposes one derived ratio clock, `ddrclk`.
- Each SoC variant implements `get_tclk`, `get_cpu_freq`, and `get_clk_ratio` callbacks such as `mv88f5181_get_cpu_freq()` and `mv88f6183_get_clk_ratio()`.
- Four `struct coreclk_soc_desc` instances package those callbacks for `mvebu_coreclk_setup()`.
- Four `CLK_OF_DECLARE(...)` entries bind the correct init function to each DT compatible.

## Control Flow
Every init function is a thin wrapper around `mvebu_coreclk_setup()` with the matching descriptor. The descriptor callbacks read the SAR register, map encoded values to fixed frequencies or divisors, and hand the resulting topology to the common MVEBU core-clock provider logic.

## Dependencies
Depends on MVEBU `common.h`, OF early-init hooks, and MMIO reads from the SAR region. There is no local gate or mux registration in this file.

## Integration Points
The clocks published here become the root inputs for Orion board code and peripheral drivers that request `tclk`, `cpuclk`, or `ddrclk` from the DT clock provider.

## Risks
The file encodes four subtly different SAR formats in one translation unit, so copy-paste mistakes between variants are easy. Unsupported SAR values generally collapse to zero-rate outputs, which may only surface later when peripheral timing fails.

## Test/Build Signals
Build-time coverage is any Orion DT kernel selecting these compatibles. Runtime confidence comes from successful early registration on each variant and clock summaries that match documented TCLK and CPU strap options.
