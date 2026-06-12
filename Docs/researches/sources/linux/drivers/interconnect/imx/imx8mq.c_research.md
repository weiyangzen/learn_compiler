# Research: sources/linux/drivers/interconnect/imx/imx8mq.c

## Purpose
`imx8mq.c` defines the i.MX8MQ interconnect topology and registers it through the common i.MX provider implementation.

## Important APIs/Data Structures
It defines DRAM and NOC adjustment descriptors with `bw_div = 4`, and a `nodes[]` table for NOC, DRAM, OCRAM, A53, VPU, GPU, DCSS, USB, display, audio, Ethernet, storage, PCIe, and PL301_MAIN paths. The platform driver uses `imx8mq_icc_probe()`.

## Control Flow
Probe calls `imx_icc_register()` without NoC settings. The common helper builds the graph and provider. The driver sets `.sync_state = icc_sync_state`, allowing the core to drop initial bandwidth floors after provider synchronization.

## Dependencies
The file depends on `dt-bindings/interconnect/imx8mq.h`, `imx.h`, interconnect provider declarations, and platform module infrastructure.

## Integration Points
It binds to `imx8mq-interconnect` and contributes to the core interconnect provider list. Consumers in device tree target the onecell node IDs from the dt-binding header.

## Risks
The topology is a simplified subset that merges skipped PL301 NICs into PL301_MAIN. Incorrect links can cause `path_find()` failures or under-modeled shared bandwidth. Sync-state behavior must align with provider counting in `core.c`.

## Test/Build Signals
Compile coverage is via `CONFIG_INTERCONNECT_IMX8MQ`. Runtime signals include `icc_sync_state()` debug messages and visible i.MX8MQ nodes in interconnect debugfs summaries.
