# Research: sources/linux/drivers/interconnect/imx/imx8mp.c

## Purpose
`imx8mp.c` describes the i.MX8MP interconnect topology and per-master NoC priority settings. It is the i.MX file in this subset that actively passes NoC register programming data to the common helper.

## Important APIs/Data Structures
`imx8mp_noc_adj` sets main NOC bandwidth scaling with `bw_div = 16`. `noc_setting_nodes[]` is indexed by i.MX8MP node IDs and assigns NoC register offsets, fixed mode, priority levels, and optional external control for many masters. `nodes[]` describes NOC, OCRAM, DRAM, CPU, audio, GPU, HDMI, HSIO, media, video, and PL301_MAIN links.

## Control Flow
Probe calls `imx_icc_register(pdev, nodes, ARRAY_SIZE(nodes), noc_setting_nodes)`. The common helper maps the NoC MMIO region and, when bandwidth is nonzero, writes priority/mode/ext-control registers for nodes with fixed settings. Nodes marked `IMX_NOC_MODE_UNCONFIGURED` are logged and skipped by the common setter.

## Dependencies
The file depends on `dt-bindings/interconnect/fsl,imx8mp.h`, `imx.h`, platform driver infrastructure, and the common `imx.c` implementation.

## Integration Points
It binds as `imx8mp-interconnect` and exposes node IDs for device tree consumers. NoC settings integrate with `imx_icc_node_set()` through the settings pointer passed at registration.

## Risks
Because `noc_setting_nodes[]` is indexed directly by dt-binding node ID, ID drift or sparse unexpected values can misapply settings. Unsupported NoC modes return `-EOPNOTSUPP` and fail bandwidth updates. Nodes without DRAM adjustment descriptors do not issue PM QoS requests, relying instead on NoC priority behavior.

## Test/Build Signals
Build requires `CONFIG_INTERCONNECT_IMX8MP` and the fsl i.MX8MP dt-binding header. Runtime debug logs show mode, priority, and ext-control writes when consumers vote nonzero bandwidth.
