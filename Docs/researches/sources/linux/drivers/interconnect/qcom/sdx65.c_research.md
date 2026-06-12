# Research: sources/linux/drivers/interconnect/qcom/sdx65.c

## Purpose

This file registers the Qualcomm SDX65 RPMh interconnect topology. It describes the SDX65 memory-controller virtual provider, memory NoC, and system NoC so the common Qualcomm RPMh interconnect code can service bandwidth requests.

## Important APIs/Data Structures

- `struct qcom_icc_node` objects encode masters, slaves, and bridge nodes such as `llcc_mc`, `acm_tcu`, `xm_apps_rdwr`, `qnm_aggre_noc`, `qnm_ipa`, `qnm_memnoc`, `qnm_memnoc_pcie`, `xm_pcie`, `xm_usb3`, `xm_sdc1`, and QDSS endpoints.
- `struct qcom_icc_bcm` tables include core vote groups such as `bcm_mc0`, `bcm_sh0`, `bcm_sh1`, `bcm_sh3`, peripheral groups `bcm_pn*`, and system NoC groups `bcm_sn*`.
- `sdx65_mc_virt`, `sdx65_mem_noc`, and `sdx65_system_noc` are the provider descriptors consumed by the common RPMh probe.
- `qnoc_of_match` binds `qcom,sdx65-mc-virt`, `qcom,sdx65-mem-noc`, and `qcom,sdx65-system-noc`.
- The driver implementation is intentionally table driven and delegates behavior to `qcom_icc_rpmh_probe` and `qcom_icc_rpmh_remove`.

## Control Flow

- OF matching selects the descriptor for the platform device being probed.
- `qcom_icc_rpmh_probe` registers the selected node graph and BCMs as an interconnect provider.
- Generic interconnect requests are resolved through the node links and aggregated into RPMh BCM votes based on the selected path and bandwidth values.
- Module/platform removal calls `qcom_icc_rpmh_remove`, which unregisters the provider state established by probe.

## Dependencies

- Linux interconnect core and provider APIs.
- SDX65 device-tree binding IDs from `<dt-bindings/interconnect/qcom,sdx65.h>`.
- Shared Qualcomm BCM voter and RPMh interconnect support from `bcm-voter.h` and `icc-rpmh.h`.
- Platform driver, OF module table, and module metadata infrastructure.

## Integration Points

- Device tree instantiates the three compatible strings in `qnoc_of_match`.
- Consumer drivers request SDX65 interconnect paths using binding IDs that index the node arrays in this file.
- Important path families include apps and TCU traffic to LLCC or memory, system NoC traffic to configuration slaves, PCIe, USB3, SDC1, IPA, QPIC, crypto, and QDSS tracing.
- `icc_sync_state` is wired into the driver so final provider synchronization is handled by the interconnect core.

## Risks

- SDX65's topology resembles SDX55 but differs in node widths, available endpoints, and BCM group composition. Treating the files as interchangeable risks incorrect votes.
- Wide link lists for nodes like `qhm_qdss_bam`, `qnm_aggre_noc`, `qnm_ipa`, and `qnm_memnoc` are easy to corrupt during manual edits.
- BCM groups such as `bcm_pn0`, `bcm_sn7`, and `bcm_sn10` encode hardware vote domains; moving nodes between them changes power and bandwidth behavior.
- Compile success does not validate the fabric graph. Most topology mistakes surface only when a consumer resolves or exercises a particular path.

## Test/Build Signals

- Build signal: compile coverage should include the SDX65 binding header and common `icc-rpmh`/BCM voter support.
- Probe signal: all three SDX65 compatible providers should bind and register without missing-node or RPMh initialization errors.
- Runtime signal: apps-to-memory, PCIe, USB3, IPA, SDC1, QPIC, crypto, and QDSS consumers should be able to request bandwidth paths.
- Diagnostic signal: path lookup failures, invalid provider indexes, or unexpected RPMh vote behavior point to descriptor, link, or BCM-table regressions.
