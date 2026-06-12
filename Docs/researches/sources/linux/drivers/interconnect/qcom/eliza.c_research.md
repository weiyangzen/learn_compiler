# Research: sources/linux/drivers/interconnect/qcom/eliza.c

## Purpose
`eliza.c` is a Qualcomm RPMH NoC descriptor driver for Eliza-based platforms. It defines static interconnect nodes, BCM groups, provider descriptors, OF compatibles, and a platform driver that delegates runtime logic to the common RPMH interconnect implementation.

## Important APIs/Data Structures
The file is dominated by `struct qcom_icc_node` definitions with names, channels, bus widths, IDs, links, and QoS metadata; `struct qcom_icc_bcm` definitions grouping nodes into BCM resources; node pointer arrays; BCM pointer arrays; and `struct qcom_icc_desc` instances for NoC blocks such as aggre NOCs, CNOCs, GEM NOC, LPASS NOCs, MC virtual, MMSS NOC, NSP NOC, PCIe ANOC, and system NOC.

## Control Flow
At init, `core_initcall(qnoc_driver_init)` registers a platform driver. Matching OF compatibles provide a descriptor to `qcom_icc_rpmh_probe()`. The common RPMH code creates nodes, links them, associates BCMs with a voter, and handles votes. Removal delegates to `qcom_icc_rpmh_remove()`.

## Dependencies
The file depends on `dt-bindings/interconnect/qcom,eliza-rpmh.h`, `icc-rpmh.h`, `bcm-voter.h`, RPMH-capable Qualcomm interconnect support, and platform/OF infrastructure.

## Integration Points
OF match entries include `qcom,eliza-aggre1-noc`, `qcom,eliza-cnoc-main`, `qcom,eliza-gem-noc`, `qcom,eliza-mmss-noc`, and related block compatibles. The driver sets `.sync_state = icc_sync_state` to integrate with core boot synchronization.

## Risks
As a large generated-style descriptor file, correctness depends on dt-binding ID alignment, complete link arrays, correct BCM membership, and accurate channel/buswidth values. Some descriptors mark `qos_requires_clocks`, so missing clocks in device tree can affect QoS programming. There is little local logic to catch descriptor mistakes at compile time.

## Test/Build Signals
Build requires `CONFIG_INTERCONNECT_QCOM_ELIZA`, which selects RPMH and BCM voter support. Runtime validation should check provider probe for each compatible, debugfs graph connectivity, and RPMH BCM vote traffic under bandwidth requests.
