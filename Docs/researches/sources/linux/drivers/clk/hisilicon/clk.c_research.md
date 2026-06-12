# Research: sources/linux/drivers/clk/hisilicon/clk.c

## Purpose
Provides the shared HiSilicon clock helper layer used by multiple SoC-specific drivers to allocate register mappings, register common clock types, and publish onecell providers.

## Important APIs/Data Structures
Core type is `struct hisi_clock_data`, holding the MMIO base and `clk_onecell_data`. Exported helpers include `hisi_clk_alloc()`, `hisi_clk_init()`, `hisi_clk_register_fixed_rate()`, `..._fixed_factor()`, `..._mux()`, `..._phase()`, `..._divider()`, `..._gate()`, `hisi_clk_register_gate_sep()`, and `hi6220_clk_register_divider()`.

## Control Flow
`hisi_clk_alloc()` is the platform-driver path using devm allocation and `platform_get_resource()`. `hisi_clk_init()` is the early-DT path using `of_iomap()` and installs the OF provider immediately. Each registration helper loops over a descriptor array, creates the clock object with the common clock framework or a HiSilicon custom constructor, optionally registers an alias, stores the handle in the onecell table, and performs local unwind on error where implemented.

## Dependencies
Depends on `clk.h` descriptor definitions, Linux common clock provider primitives, OF/provider support, and the custom HiSilicon separated gate and Hi6220 divider implementations.

## Integration Points
This file is the glue every listed HiSilicon SoC driver uses. It standardizes how clock tables become runtime providers and how aliases reach legacy `clkdev` consumers.

## Risks
Error handling is inconsistent across helpers: some fully unwind, while `hisi_clk_register_phase()`, `hisi_clk_register_gate_sep()`, and `hi6220_clk_register_divider()` continue or return without symmetric cleanup. `hisi_clk_init()` installs the provider before later registrations run, so partially initialized trees are possible if a later step fails silently.

## Test/Build Signals
All helper entry points are exported GPL symbols. Boot logs from any HiSilicon clock driver effectively validate this layer because failures originate here with consistent `failed to register clock` messages.
