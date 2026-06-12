# Research: sources/linux/drivers/clk/clk-scpi.c

## Purpose
This driver exposes ARM SCPI-managed clocks, including both generic variable clocks and DVFS-indexed clocks, to the common clock framework. It also creates a virtual cpufreq platform device when a DVFS clock provider is present so the cpufreq stack can bind to SCPI-backed CPU frequency control.

## Important APIs/Data Structures
`struct scpi_clk` stores a clock ID, `clk_hw`, optional DVFS OPP table pointer, and the `scpi_ops` function table returned by `get_scpi_ops()`. There are two main `clk_ops` implementations: `scpi_clk_ops` for generic value-based clocks and `scpi_dvfs_ops` for clocks controlled by DVFS indices. `struct scpi_clk_data` holds the list of registered clocks for a single DT child provider.

## Control Flow
`scpi_clocks_probe()` first verifies SCPI firmware availability, then walks each child node under `arm,scpi-clocks`. `scpi_clk_add()` reads `clock-output-names` and `clock-indices`, allocates one `scpi_clk` per entry, initializes the correct operation set based on the child's compatible string, registers the clocks, and adds an OF provider for that child. If the child is a DVFS provider, probe also creates a `scpi-cpufreq` platform device. Runtime operations either call `clk_get_val/clk_set_val` directly or translate requested frequencies to SCPI DVFS OPP indices.

## Dependencies
The implementation depends on the SCPI firmware protocol layer, the platform bus, OF child-node structure, and the common clock framework. DVFS behavior additionally depends on firmware exposing OPP tables through `dvfs_get_info()`.

## Integration Points
Board DT describes one parent `arm,scpi-clocks` node with children using `arm,scpi-variable-clocks` or `arm,scpi-dvfs-clocks`. Downstream consumers request the resulting OF providers, while cpufreq integration is achieved through the synthetic `scpi-cpufreq` device.

## Risks
The generic variable-clock path cannot predict the final programmed rate, so `determine_rate` is intentionally weak and relies on firmware to resolve requests. Resource teardown is slightly awkward: `scpi_clocks_remove()` iterates child nodes but deletes the provider on the parent node each time, which is easy to misread and fragile if the provider layout changes. As with any firmware-backed clock provider, correctness depends heavily on SCPI implementation quality.

## Test/Build Signals
This is a normal platform module with OF matching on `arm,scpi-clocks`. Practical validation comes from successful child-provider registration and appearance of the virtual cpufreq device when DVFS children exist. The file includes no explicit tests.
