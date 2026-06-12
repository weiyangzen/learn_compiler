# Research: sources/linux/drivers/interconnect/mediatek/icc-emi.c

## Purpose
`icc-emi.c` implements the common MediaTek External Memory Interface interconnect provider for SoCs whose bandwidth control is handled through DVFSRC requests.

## Important APIs/Data Structures
Exports are `mtk_emi_icc_probe()` and `mtk_emi_icc_remove()`. Provider callbacks are `mtk_emi_icc_aggregate()` and `mtk_emi_icc_set()`. Per-node data is `struct mtk_icc_node`, and per-SoC descriptors are `struct mtk_icc_desc` from `icc-emi.h`.

## Control Flow
Probe obtains the matched SoC descriptor, allocates a provider and onecell data, creates each non-NULL node, attaches static node data, creates links, and registers the provider. Aggregation saturates average bandwidth on overflow, tracks max peak, and mirrors values into the node data. `set()` examines the destination node endpoint type: normal endpoints do nothing, EMI endpoints send peak and average DVFSRC requests, and HRT endpoints send high-real-time bandwidth requests.

## Dependencies
The file depends on interconnect provider APIs, OF match data, platform devices, overflow helpers, and `mtk_dvfsrc_send_request()` from MediaTek DVFSRC support.

## Integration Points
SoC files provide static `mtk_icc_node` arrays and OF compatible strings. Consumers vote through normal interconnect APIs; the final hardware side effect is a DVFSRC command issued against the parent device.

## Risks
Static node data stores aggregate state, so each matched descriptor should be instantiated only in ways that do not share mutable aggregate arrays across independent providers. Link creation return values are not checked in the loop, so a failed link could leave an incomplete graph until later path lookup fails. Unknown endpoint values fail votes with `-EINVAL`.

## Test/Build Signals
The common object builds under `CONFIG_INTERCONNECT_MTK_DVFSRC_EMI`. Runtime failures show as DVFSRC request errors in logs. There is no KUnit coverage in this subset.
