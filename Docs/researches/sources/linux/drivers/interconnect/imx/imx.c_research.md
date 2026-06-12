# Research: sources/linux/drivers/interconnect/imx/imx.c

## Purpose
`imx.c` implements the shared interconnect provider logic for i.MX SoCs. It turns static SoC topology descriptors into core `icc_node`s, optionally programs NoC priority registers, and translates aggregated bandwidth into PM QoS minimum frequency requests.

## Important APIs/Data Structures
Private `struct imx_icc_node` stores a descriptor, optional NoC setting, QoS target device, PM QoS request, and backpointer to `imx_icc_provider`. Exported APIs are `imx_icc_register()` and `imx_icc_unregister()`. Provider callbacks include `imx_icc_set()` and `imx_icc_get_bw()`.

## Control Flow
`imx_icc_register()` allocates onecell data sized by maximum node ID, initializes provider callbacks, optionally maps the NoC register base, registers all nodes, creates links, and registers the provider. `imx_icc_node_set()` programs fixed NoC priority/mode registers when a node has settings and nonzero peak bandwidth, then updates PM QoS frequency from `(avg + peak) * bw_mul / bw_div`. Unregistration deregisters the provider and destroys each node, removing active PM QoS requests.

## Dependencies
The file depends on interconnect provider APIs, platform devices, OF phandle lookup, I/O memory mapping, and device PM QoS. SoC-specific descriptor formats come from `imx.h`.

## Integration Points
SoC drivers pass descriptor arrays from `imx8mm.c`, `imx8mn.c`, `imx8mp.c`, and `imx8mq.c`. Consumers resolve nodes through `of_icc_xlate_onecell`. PM QoS phandles such as `fsl,ddrc` connect interconnect votes to devfreq-like frequency constraints.

## Risks
`imx_icc_node_add()` returns `-EEXIST` if a reused core node already has data, but the newly created or found node is not destroyed in that branch. PM QoS scaling depends on valid phandles and available platform devices; missing devices can defer probe. Frequency requests above `S32_MAX` fail with `-ERANGE`. NoC modes other than fixed or unconfigured are rejected.

## Test/Build Signals
The module exports common helper symbols and is built by `CONFIG_INTERCONNECT_IMX`. Runtime debug output reports NoC priority writes and PM QoS frequency votes; build coverage also depends on SoC modules that call the exports.
