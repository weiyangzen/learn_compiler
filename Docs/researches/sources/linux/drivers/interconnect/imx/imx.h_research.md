# Research: sources/linux/drivers/interconnect/imx/imx.h

## Purpose
`imx.h` defines the shared descriptor contract used by i.MX interconnect SoC files and the common implementation in `imx.c`.

## Important APIs/Data Structures
It defines NoC priority/mode constants, register offsets, `struct imx_icc_provider`, `struct imx_icc_node_adj_desc`, `struct imx_icc_node_desc`, and `struct imx_icc_noc_setting`. Descriptor macros `DEFINE_BUS_INTERCONNECT`, `DEFINE_BUS_MASTER`, and `DEFINE_BUS_SLAVE` compactly describe topology. It declares `imx_icc_register()` and `imx_icc_unregister()`.

## Control Flow
The header has no runtime flow, but the macros populate node IDs, names, adjustment descriptors, link counts, and link arrays. `imx.c` later consumes these descriptors to allocate core nodes, create links, map NoC settings, and issue PM QoS requests.

## Dependencies
It includes kernel argument/counting helpers, bit helpers, types, and interconnect provider definitions. `struct platform_device` is forward declared to avoid broader includes.

## Integration Points
All listed i.MX8M SoC drivers include this header. Device tree dt-binding IDs index into descriptor arrays and onecell data, while adjustment descriptors connect nodes to PM QoS-managed devices.

## Risks
`IMX_ICC_MAX_LINKS` caps static links at four; descriptors exceeding that need a header change. NoC setting arrays are indexed by node ID, so sparse or very large IDs can waste memory or cause incorrect settings if dt-binding IDs drift.

## Test/Build Signals
Compilation of `imx.c` and SoC descriptor files validates macro arity, structure layout, and exported prototypes. There is no direct unit test for descriptor correctness in this subset.
