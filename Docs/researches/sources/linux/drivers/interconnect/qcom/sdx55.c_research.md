# Research: sources/linux/drivers/interconnect/qcom/sdx55.c

## Purpose

This file provides the Qualcomm SDX55 RPMh interconnect topology. It registers the modem-oriented SDX55 memory, system, and virtual memory-controller fabrics with the Linux interconnect framework using static node graphs and BCM voting groups.

## Important APIs/Data Structures

- `struct qcom_icc_node` instances describe SDX55 endpoints and bridges such as `llcc_mc`, `acm_tcu`, `xm_apps_rdwr`, `qnm_aggre_noc`, `qnm_memnoc`, `qnm_memnoc_pcie`, `xm_emac`, `xm_pcie`, `xm_usb3`, and the QDSS/debug nodes.
- `struct qcom_icc_bcm` entries group nodes into RPMh voting buckets including memory (`bcm_mc0`), shared LLCC/system paths (`bcm_sh*`), peripheral/config paths (`bcm_pn*`), and SNOC paths (`bcm_sn*`).
- Descriptor tables `sdx55_mc_virt`, `sdx55_mem_noc`, and `sdx55_system_noc` expose the node and BCM arrays for the three supported provider instances.
- `qnoc_of_match` maps `qcom,sdx55-mc-virt`, `qcom,sdx55-mem-noc`, and `qcom,sdx55-system-noc` to those descriptors.
- The platform driver uses the common `qcom_icc_rpmh_probe` and `qcom_icc_rpmh_remove` entry points.

## Control Flow

- Platform probing starts from an OF compatible match and obtains one of the three SDX55 descriptors.
- The common RPMh probe registers the descriptor's nodes as an interconnect provider and prepares BCM voter state.
- Consumer bandwidth requests traverse the static node graph. Requests targeting paths through LLCC, memory NoC, PCIe, USB, EMAC, IPA, QPIC, SDC, or QDSS are aggregated by common code and translated into BCM votes.
- Removal is generic and handled by `qcom_icc_rpmh_remove`.

## Dependencies

- Linux interconnect provider, platform-device, OF match, and module infrastructure.
- SDX55 binding IDs from `<dt-bindings/interconnect/qcom,sdx55.h>`.
- Qualcomm RPMh support from `icc-rpmh.h` and BCM voter support from `bcm-voter.h`.

## Integration Points

- Device tree binds three provider instances: memory controller virtual (`mc-virt`), memory NoC (`mem-noc`), and system NoC (`system-noc`).
- Consumer drivers use SDX55 master/slave IDs from the binding header to request bandwidth paths.
- The topology includes modem-relevant external interfaces such as EMAC, PCIe, USB3, SDC1, IPA-to-PCIe, and QDSS tracing, so peripheral drivers depend on these routes being present.
- `icc_sync_state` is used to synchronize the provider after interconnect consumers have had a chance to vote.

## Risks

- Several system NoC masters link to broad lists of slaves. Omitting a slave from nodes such as `qnm_aggre_noc`, `qnm_ipa`, or `qhm_qdss_bam` can break only specific peripheral paths.
- BCM membership duplicates some endpoints, such as EMAC in `bcm_sn7`; changes need care because the values are hardware topology data rather than ordinary software deduplication.
- SDX55 and SDX65 are similar but not identical. Porting changes between them can silently introduce bad channel widths, links, or BCM groupings.
- Binding ID drift between the C node arrays and `qcom,sdx55.h` would cause consumers to bind to incorrect nodes.

## Test/Build Signals

- Build signal: the file should compile with `CONFIG_INTERCONNECT_QCOM_SDX55` and the SDX55 DT binding header.
- Probe signal: `qcom,sdx55-mc-virt`, `qcom,sdx55-mem-noc`, and `qcom,sdx55-system-noc` providers should all register successfully on matching device trees.
- Runtime signal: bandwidth requests for apps-to-LLCC, memory, PCIe, IPA, USB3, EMAC, SDC1, and QDSS paths should resolve and update RPMh votes.
- Regression signal: failures usually appear as missing interconnect paths, RPMh/BCM vote errors, or peripheral performance and power anomalies.
