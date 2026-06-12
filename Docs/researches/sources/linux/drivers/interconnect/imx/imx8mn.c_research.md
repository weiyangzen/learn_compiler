# Research: sources/linux/drivers/interconnect/imx/imx8mn.c

## Purpose
`imx8mn.c` provides the static interconnect topology for i.MX8MN and binds it to the common i.MX interconnect provider implementation.

## Important APIs/Data Structures
It defines DRAM and NOC adjustment descriptors with `bw_div = 4`, then a `nodes[]` table for NOC, DRAM, OCRAM, A53, GPU, MIPI/display, USB, audio, Ethernet, storage, and PL301_MAIN paths. The main function is `imx8mn_icc_probe()`.

## Control Flow
The platform driver's probe calls `imx_icc_register()` with no NoC settings. Common registration allocates onecell data, creates nodes, links masters to intermediate nodes and memory slaves, and registers the provider. Removal calls `imx_icc_unregister`.

## Dependencies
The file depends on `dt-bindings/interconnect/imx8mn.h`, `imx.h`, and platform driver/module infrastructure.

## Integration Points
It provides the `imx8mn-interconnect` platform driver and module alias. Device tree interconnect consumers use the exported node IDs and the core onecell translator.

## Risks
The file models USB as going directly to NOC and merges several bus elements into PL301_MAIN; consumers needing finer-grained QoS would require topology expansion. PM QoS scaling relies on the common adjustment descriptors and `fsl,ddrc` phandle availability.

## Test/Build Signals
Compile coverage is via `CONFIG_INTERCONNECT_IMX8MN`. Runtime validation can use interconnect debugfs graph and bandwidth summary after consumers vote paths.
