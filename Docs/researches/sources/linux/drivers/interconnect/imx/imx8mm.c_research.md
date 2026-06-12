# Research: sources/linux/drivers/interconnect/imx/imx8mm.c

## Purpose
`imx8mm.c` describes the i.MX8MM interconnect topology and registers it as a platform driver using the shared i.MX provider implementation.

## Important APIs/Data Structures
The file defines DRAM and NOC adjustment descriptors with `bw_div = 16`, then a static `nodes[]` table with masters, slaves, and intermediate PL301/NOC nodes. The platform driver entry point is `imx8mm_icc_probe()`.

## Control Flow
Probe calls `imx_icc_register(pdev, nodes, ARRAY_SIZE(nodes), NULL)`, so no per-node NoC priority settings are programmed. The common helper creates nodes and links for CPU, VPU, GPU, display, HSIO, audio, Ethernet, storage, OCRAM, and DRAM paths. Remove uses `imx_icc_unregister`.

## Dependencies
The file depends on `dt-bindings/interconnect/imx8mm.h` for node IDs, the common `imx.h` macros, module/platform driver support, and the common `imx.c` exports.

## Integration Points
It binds to platform name `imx8mm-interconnect` and alias `platform:imx8mm-interconnect`. Consumers reference the dt-binding IDs through device tree interconnect phandles.

## Risks
The topology is intentionally simplified and merges/skips several PL301 NICs, so modeling errors affect bandwidth path aggregation. No `.sync_state` callback is set in this driver, unlike `imx8mq.c`, so boot-floor behavior depends on generic provider counting and platform integration.

## Test/Build Signals
Build requires `CONFIG_INTERCONNECT_IMX8MM` and the dt-binding header. Runtime signals are provider registration and debugfs graph nodes for the named topology.
