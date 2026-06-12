# Research: sources/linux/drivers/interconnect/qcom/icc-rpmh.c

## Purpose

This file implements the shared Qualcomm RPMh interconnect provider runtime used by SoC table drivers such as Kaanapali and Milos. It bridges Linux interconnect framework callbacks to Qualcomm Bus Clock Manager voting, RPMh command-db metadata, and optional static NoC QoS register programming. The source is not a topology description itself; it consumes `struct qcom_icc_desc` data supplied through device-tree match data and turns that descriptor into registered `icc_node` objects, links, BCM associations, and a provider.

## Important APIs/Data Structures

- `qcom_icc_pre_aggregate()` resets per-node bucket totals (`sum_avg`, `max_peak`) before a new interconnect aggregation pass and queues each attached BCM in the provider's voter.
- `qcom_icc_aggregate()` handles tagged bandwidth aggregation across `QCOM_ICC_NUM_BUCKETS`, summing average bandwidth and taking max peak bandwidth for buckets selected by the tag. Empty tags are treated as `QCOM_ICC_TAG_ALWAYS`.
- `qcom_icc_set()` commits all pending BCM votes through `qcom_icc_bcm_voter_commit()`.
- `qcom_icc_bcm_init()` reads the BCM RPMh address and auxiliary command-db data, fills `aux_data`, initializes list heads, applies a default `vote_scale`, and links qnodes back to their BCMs.
- `qcom_icc_rpmh_probe()` allocates the provider, creates interconnect nodes, links them, optionally initializes QoS register access, registers the provider, and populates child NoC devices.
- `qcom_icc_rpmh_remove()` deregisters the provider and removes its nodes.

## Control Flow

Probe starts by fetching `struct qcom_icc_desc` through `of_device_get_match_data()`. It allocates a Qualcomm provider wrapper and `icc_onecell_data`, initializes generic provider callbacks, stores descriptor arrays, and obtains a BCM voter with `of_bcm_voter_get()`. Each descriptor BCM is initialized through command-db access. Each non-null qnode is assigned a dynamic `icc_node` if needed, named, attached to the provider, linked to its `link_nodes`, and exposed in onecell data.

If the descriptor has a regmap config, the driver tries to reuse a parent regmap, otherwise maps resource 0 and creates an MMIO regmap. It then obtains all clocks and, when clocks are available or not required, calls the QoS configurator. QoS programming enables the clocks, walks nodes with `qosbox` data, and updates `QOS_DISABLE`, default priority, and urgency-forwarding fields for each port. Finally the provider is registered and child devices are populated if the device-tree node has children.

During runtime, the interconnect core calls `pre_aggregate`, `aggregate`, and `set`. The first clears stale bucket data and queues BCMs; the second updates node bucket totals; the third commits the voter.

## Dependencies

The file depends on Linux interconnect provider APIs, platform-device probing, regmap, clocks, device tree, memory allocation, and command-db/RPMh support reached through `bcm-voter.h`. Local contracts come from `icc-rpmh.h`, `icc-common.h`, and `bcm-voter.h`.

## Integration Points

SoC files provide `struct qcom_icc_desc` through OF match data and register platform drivers whose probe/remove callbacks are `qcom_icc_rpmh_probe()` and `qcom_icc_rpmh_remove()`. The descriptor's node arrays must use dt-binding indices so consumers can request paths by endpoint IDs. BCM names must match command-db resources because `qcom_icc_bcm_init()` refuses to proceed when an RPMh address or aux data is missing. Optional QoS depends on `qosbox` entries embedded in qnodes and on descriptor regmap configuration.

## Risks

`qcom_icc_bcm_init()` increments `qn->num_bcms` without a local bounds check against `MAX_BCM_PER_NODE`, so descriptor correctness is essential. Probe ignores the return value of `qcom_icc_bcm_init()` in the BCM loop, which means initialization failures can be missed until later voter behavior fails. QoS configuration is intentionally best-effort for many errors; if regmap or non-required clocks are missing, the provider still registers without programmed QoS. Link creation dereferences `link_nodes[j]->node`, so topology descriptors must order and define linked nodes consistently enough for all target qnodes to have a node pointer.

## Test/Build Signals

Useful build signals are successful compilation of this object with the SoC RPMh drivers that include `icc-rpmh.h`, no unresolved `EXPORT_SYMBOL_GPL` users, and no struct-layout mismatch with `bcm-voter` helpers. Runtime signals include provider registration for compatible RPMh NoC nodes, command-db lookup success for every BCM name, no `Skipping QoS` or `Failed to program QoS` logs unless expected by hardware description, visible interconnect nodes in debugfs, and successful bandwidth requests that result in RPMh BCM commits.
