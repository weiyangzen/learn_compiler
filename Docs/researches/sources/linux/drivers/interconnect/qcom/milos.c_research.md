# Research: sources/linux/drivers/interconnect/qcom/milos.c

## Purpose

This file is the Qualcomm Milos RPMh NoC topology driver. It defines the Milos interconnect graph, QoS boxes, BCM resources, descriptor groupings, OF match table, and platform-driver registration. The implementation is static data plus registration glue; all provider lifecycle and runtime aggregation/commit behavior comes from the shared RPMh helper.

## Important APIs/Data Structures

The core data structures are `struct qcom_icc_node`, `struct qcom_icc_qosbox`, `struct qcom_icc_bcm`, `struct regmap_config`, and `struct qcom_icc_desc`. The file forward-declares qnodes before defining them so link arrays can point across fabrics. QoS boxes are declared as separate static objects for many masters, including QUP, UFS, USB3, QDSS, QSPI, crypto, IPA, SDCC, GPU TCU, system TCU, GPU, LPASS, MNOC, NSP, PCIe, APSS NoC, CNOC data, PIMEM, and GIC nodes.

BCMs include `ACV`, `CE0`, `CN0`, `CN1`, `CO0`, `MC0`, `MM0`, `MM1`, `QUP0`, `QUP1`, `SH0`, `SH1`, `SN0`, `SN1`, `SN2`, `SN3`, and `SN4`. Descriptors include `milos_aggre1_noc`, `milos_aggre2_noc`, `milos_clk_virt`, `milos_cnoc_cfg`, `milos_cnoc_main`, `milos_gem_noc`, `milos_lpass_ag_noc`, `milos_mc_virt`, `milos_mmss_noc`, `milos_nsp_noc`, `milos_pcie_anoc`, and `milos_system_noc`.

## Control Flow

`qnoc_driver_init()` registers the platform driver at core init. The OF match table selects one `qcom_icc_desc` for each compatible. Probe is `qcom_icc_rpmh_probe()`, which consumes the descriptor, initializes command-db-backed BCMs, creates and links interconnect nodes, configures QoS from regmap-backed descriptors, and registers the provider. Runtime bandwidth requests follow the shared RPMh callbacks: clear qnode bucket totals, aggregate per tag, queue touched BCMs, and commit RPMh votes.

The topology splits Milos into aggre1/aggre2 NoCs for peripheral traffic, clk-virt for QUP core clock-style paths, CNOC config/main for low-speed/configuration targets, GEM NoC for central memory-facing traffic, LPASS aggregate NoC, memory-controller virtual path, MMSS NoC for camera/display/video paths, NSP NoC for compute, PCIe aggregate NoC, and system NoC for bridges from aggregate/CNOC/APSS/PIMEM/GIC to GEM NoC.

## Dependencies

The file depends on Linux device, OF, platform, module, IO, and interconnect provider APIs; the Milos dt-binding header `qcom,milos-rpmh.h`; and local `bcm-voter.h`, `icc-common.h`, and `icc-rpmh.h`. BCM names must exist in command-db. Regmap configs depend on platform resources or parent regmaps supplied by device tree. QoS programming depends on clocks only through the shared RPMh helper if clocks are described.

## Integration Points

Compatible strings are `qcom,milos-aggre1-noc`, `qcom,milos-aggre2-noc`, `qcom,milos-clk-virt`, `qcom,milos-cnoc-cfg`, `qcom,milos-cnoc-main`, `qcom,milos-gem-noc`, `qcom,milos-lpass-ag-noc`, `qcom,milos-mc-virt`, `qcom,milos-mmss-noc`, `qcom,milos-nsp-noc`, `qcom,milos-pcie-anoc`, and `qcom,milos-system-noc`. Node arrays map dt-binding endpoint IDs to qnodes; consumer drivers request bandwidth through those IDs. BCM arrays connect logical paths to RPMh BCM resources, and QoS boxes connect selected qnodes to register programming offsets.

## Risks

Because qnodes are manually linked across descriptors, a missing forward declaration, wrong `link_nodes` target, or dt-binding index mismatch can break path construction without changing code flow. Large BCMs such as `CN0` aggregate many configuration nodes, making membership omissions hard to detect by inspection. Some descriptors, such as `milos_aggre1_noc` and `milos_lpass_ag_noc`, provide no BCM array, so their role is mostly graph and QoS participation unless linked traffic reaches BCM-backed nodes. Raw QoS port offsets require hardware-accurate values.

## Test/Build Signals

Successful compilation confirms the Milos binding IDs, qnode initializers, and RPMh helper API agree. Runtime validation should show all expected `qcom,milos-*` providers binding, command-db lookup success for all listed BCM names, visible interconnect nodes under debugfs, and no unexpected QoS regmap failures. Practical tests should request bandwidth on storage, USB3, PCIe, GPU, display/camera/video, LPASS, NSP, and memory paths and confirm RPMh votes are emitted through the intended BCMs.
