# Research: sources/linux/drivers/interconnect/qcom/sdx75.c

## Purpose

This file defines the Qualcomm SDX75 RPMh interconnect providers. It covers clock virtual, data-center NoC, GEM NoC, memory-controller virtual, PCIe aggregate NoC, and system NoC fabrics for SDX75 modem-class SoCs.

## Important APIs/Data Structures

- `struct qcom_icc_node` entries describe SDX75 masters and slaves such as QUP core, CNOC, system TCU, apps, MDSP, PCIe, GEM NoC, LLCC, memory, EMAC, IPA, USB, SDC, QPIC, QDSS, and configuration endpoints.
- `struct qcom_icc_bcm` groups include `bcm_ce0`, `bcm_cn0`, `bcm_mc0`, `bcm_qup0`, `bcm_sh*`, and `bcm_sn*`, reflecting SDX75 RPMh BCM vote domains.
- `struct qcom_icc_desc` instances are provided for `sdx75_clk_virt`, `sdx75_dc_noc`, `sdx75_gem_noc`, `sdx75_mc_virt`, `sdx75_pcie_anoc`, and `sdx75_system_noc`.
- `qnoc_of_match` maps six SDX75 compatible strings to those descriptors.
- The file includes `icc-common.h` in addition to `icc-rpmh.h` and `bcm-voter.h`, and installs `icc_sync_state` in the platform driver.

## Control Flow

- Platform registration is performed from a `core_initcall`, so the interconnect providers are registered early enough for dependent devices.
- OF matching selects the descriptor for the concrete provider instance.
- `qcom_icc_rpmh_probe` registers the selected graph and BCM vote groups with the interconnect framework.
- Client bandwidth requests are resolved through the static node links. Common RPMh code handles aggregation and BCM voting; this file supplies the SDX75-specific graph and vote-domain membership.
- `qcom_icc_rpmh_remove` and `module_exit` handle provider unregistration.

## Dependencies

- Linux interconnect provider APIs and platform device infrastructure.
- SDX75 interconnect binding IDs from `<dt-bindings/interconnect/qcom,sdx75.h>`.
- Qualcomm shared helpers from `icc-rpmh.h`, `bcm-voter.h`, and `icc-common.h`.
- RPMh firmware behavior for BCM voting and interconnect scaling.

## Integration Points

- Device tree binds `qcom,sdx75-clk-virt`, `qcom,sdx75-dc-noc`, `qcom,sdx75-gem-noc`, `qcom,sdx75-mc-virt`, `qcom,sdx75-pcie-anoc`, and `qcom,sdx75-system-noc`.
- SDX75 consumers use binding IDs for paths across LLCC/memory, PCIe Gen3 controllers, EMAC, USB3, IPA, QPIC, SDCC, QDSS, and configuration buses.
- PCIe is a major integration point: the file has distinct PCIe nodes, PCIe configuration slaves, and a `pcie-anoc` descriptor.
- The clock virtual descriptor connects QUP core master/slave nodes through `bcm_qup0`.

## Risks

- This topology has several newer SDX75-specific paths, including multiple PCIe controllers and EMAC instances. Misplacing one endpoint can affect only a narrow hardware block and be missed by generic tests.
- Some descriptors, such as `dc_noc`, have node arrays without BCM arrays, so consumers depend on the common code accepting descriptor shapes that differ from larger vote-backed providers.
- BCM groups with many nodes, especially `bcm_cn0` and `bcm_sn1`, encode dense hardware vote domains and are error prone to maintain manually.
- The early `core_initcall` registration means broken probe behavior can affect dependent devices early in boot.

## Test/Build Signals

- Build signal: SDX75 support should compile with the SDX75 binding header and shared Qualcomm interconnect helpers.
- Probe signal: all six compatible providers should register from device tree and expose interconnect paths.
- Runtime signal: PCIe, EMAC, USB3, IPA, QPIC, SDC, QDSS, apps, MDSP, LLCC, and memory paths should accept bandwidth votes.
- Boot signal: because the driver registers via `core_initcall`, boot logs should be checked for early interconnect probe failures or deferred consumers.
