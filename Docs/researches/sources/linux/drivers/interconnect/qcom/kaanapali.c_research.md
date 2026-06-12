# Research: sources/linux/drivers/interconnect/qcom/kaanapali.c

## Purpose

This file is the Qualcomm Kaanapali RPMh NoC topology driver. It describes Kaanapali interconnect nodes, their links, QoS programming data, BCM resources, provider descriptors, device-tree compatible strings, and platform-driver registration. Runtime behavior is delegated to the shared RPMh provider helpers in `icc-rpmh.c`; this file supplies the static SoC data.

## Important APIs/Data Structures

The source uses `struct qcom_icc_node` for masters, slaves, and internal NoC bridge/service nodes. Many qnodes include inline `struct qcom_icc_qosbox` data with port offsets, priority `2`, disabled priority forwarding, and urgency-forwarding settings. `struct qcom_icc_bcm` instances model RPMh resources including `ACV`, `CE0`, `CN0`, `CN1`, `CO0`, `LP0`, `MC0`, `MM0`, `MM1`, `QPC0`, `QUP0` through `QUP4`, `SH0`, `SH1`, and `SN0`/`SN2`/`SN3`/`SN4`. Some BCMs have `enable_mask`, `keepalive`, or `vote_scale = 1` for QUP virtual clocks.

The provider descriptors include:

- `kaanapali_aggre_noc`
- `kaanapali_clk_virt`
- `kaanapali_cnoc_cfg`
- `kaanapali_cnoc_main`
- `kaanapali_gem_noc`
- `kaanapali_lpass_ag_noc`
- `kaanapali_lpass_lpiaon_noc`
- `kaanapali_lpass_lpicx_noc`
- `kaanapali_mc_virt`
- `kaanapali_mmss_noc`
- `kaanapali_nsp_noc`
- `kaanapali_pcie_anoc`
- `kaanapali_system_noc`

## Control Flow

The platform driver registers at `core_initcall()` and matches one of the Kaanapali compatibles. The shared `qcom_icc_rpmh_probe()` receives the selected descriptor through OF match data, initializes any listed BCMs, creates interconnect nodes at the descriptor array indices, links nodes through `link_nodes`, optionally configures QoS from the descriptor regmap, and registers the provider. Remove calls the shared RPMh remove function.

Topologically, the file splits hardware into independent providers. Aggregate NoC nodes represent QUP, UFS, USB, QDSS, SDCC, IPA, and other peripheral masters into A1/A2 NoC-to-SNOC slaves. CNOC config/main cover configuration and always-on peripherals. GEM NoC covers application/GPU/modem/memory-facing traffic toward LLCC and CNOC. LPASS, memory-controller virtual, multimedia, compute, PCIe, and system NoC descriptors cover their own fabrics and bridge nodes.

## Dependencies

The file includes Linux interconnect provider support, module and OF platform headers, `dt-bindings/interconnect/qcom,kaanapali-rpmh.h`, and local RPMh headers `bcm-voter.h` and `icc-rpmh.h`. It depends on the shared RPMh probe/remove callbacks, BCM voter implementation, command-db data for every BCM name, and device-tree nodes with matching compatibles and resources for MMIO QoS regmaps where descriptors provide `regmap_config`.

## Integration Points

Device-tree compatible strings map each Kaanapali NoC block to a descriptor, for example `qcom,kaanapali-aggre-noc`, `qcom,kaanapali-clk-virt`, `qcom,kaanapali-cnoc-cfg`, `qcom,kaanapali-gem-noc`, `qcom,kaanapali-mmss-noc`, `qcom,kaanapali-pcie-anoc`, and `qcom,kaanapali-system-noc`. Descriptor node arrays use dt-binding IDs such as `MASTER_QUP_0`, `SLAVE_A1NOC_SNOC`, `MASTER_APPSS_PROC`, and `SLAVE_LLCC`. QoS programming integrates through per-descriptor regmap configs; `aggre_noc` and `pcie_anoc` set `qos_requires_clocks = true`.

## Risks

The file is table-heavy, so index drift between `qcom,kaanapali-rpmh.h` and descriptor arrays would expose wrong endpoints to consumers. BCM membership must be complete because bandwidth requests are committed only through BCMs linked during probe. QoS offsets are raw register offsets, so incorrect values can silently program the wrong registers. Descriptors without BCM arrays still register nodes, but their bandwidth requests may be limited to topology participation rather than RPMh votes. `qos_requires_clocks` means missing clock descriptions can skip QoS for selected providers.

## Test/Build Signals

Build signals include successful compilation against `icc-rpmh.h`, the Kaanapali dt-binding header, and exported RPMh helpers. Runtime signals include platform devices matching all expected `qcom,kaanapali-*` compatibles, no missing command-db BCM resource errors, successful provider registration for each NoC block, interconnect debugfs visibility for the named qnodes, and absence of unexpected QoS clock/regmap warnings. Exercising consumers for QUP, UFS, USB3, PCIe, multimedia, GPU, and memory paths should produce RPMh BCM votes.
