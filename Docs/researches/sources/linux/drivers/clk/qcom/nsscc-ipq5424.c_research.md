# Research: sources/linux/drivers/clk/qcom/nsscc-ipq5424.c

## Purpose
This driver provides the NSS clock controller for Qualcomm IPQ5424. It manages the clock tree feeding NSS datapath blocks such as CE, EIP, PPE, port MAC/RX/TX paths, UNIPHY interfaces, and XGMAC PTP references, while also exporting reset controls and interconnect clock-hardware mappings used by the SoC’s NoC/ICC layer.

## Important APIs/Data Structures
- `parent_map` and `clk_parent_data` tables encode the selectable parents for generic NSS roots and for each UNIPHY-backed port clock domain.
- `struct clk_rcg2` roots such as `nss_cc_ce_clk_src`, `nss_cc_cfg_clk_src`, `nss_cc_eip_bfdcd_clk_src`, `nss_cc_ppe_clk_src`, and the per-port RX/TX sources define programmable upstream rates.
- `struct freq_tbl` is used for fixed source/divider selections on CE, config, EIP/BFDCD, and PPE clocks.
- `struct freq_multi_tbl` plus supporting `freq_conf` tables are used for port RX/TX sources so the same logical rate can be synthesized from different UNIPHY parent/divider combinations.
- `struct clk_branch` instances expose gated clocks for datapath engines, NoC crossings, per-port MAC/RX/TX clocks, PPE sub-blocks, UNIPHY clocks, and XGMAC reference paths.
- `struct qcom_reset_map nss_cc_ipq5424_resets[]` publishes a large reset/areset inventory aligned with PPE, port, UNIPHY, XGMAC, and NSSNOC blocks.
- `struct qcom_icc_hws_data icc_ipq5424_nss_hws[]` links selected interconnect master/slave pairs to the clocks that must be active for those paths.
- `struct qcom_cc_desc nss_cc_ipq5424_desc` aggregates clock, reset, regmap, and ICC metadata for the shared Qualcomm probe helpers.

## Control Flow
- Static declarations establish the full controller model: parent maps, frequency tables, RCGs, branches, reset mappings, regmap limits, and ICC hardware associations.
- `nss_cc_ipq5424_probe()` performs a runtime-PM-aware bring-up sequence before clock registration:
  1. enables runtime PM with `devm_pm_runtime_enable()`,
  2. creates PM clock support via `devm_pm_clk_create()`,
  3. attaches the `"bus"` clock with `pm_clk_add()`,
  4. powers the device up using `pm_runtime_resume_and_get()`,
  5. calls `qcom_cc_probe(pdev, &nss_cc_ipq5424_desc)`,
  6. drops the runtime-PM reference with `pm_runtime_put()`.
- The driver’s `dev_pm_ops` uses `SET_RUNTIME_PM_OPS(pm_clk_suspend, pm_clk_resume, NULL)`, so PM clock helpers coordinate suspend/resume around the same `"bus"` dependency.
- The platform driver also sets `.sync_state = icc_sync_state`, tying provider finalization to the interconnect framework’s deferred synchronization model.

## Dependencies
- Linux PM/runtime and PM clock helpers from `linux/pm_runtime.h` and `linux/pm_clock.h`.
- Interconnect integration via `linux/interconnect-provider.h` and `icc_sync_state`.
- Qualcomm clock-controller internals from `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, and `reset.h`.
- Device-tree IDs from `dt-bindings/clock/qcom,ipq5424-nsscc.h`, `dt-bindings/reset/qcom,ipq5424-nsscc.h`, and `dt-bindings/interconnect/qcom,ipq5424.h`.

## Integration Points
- NSS, PPE, and Ethernet datapath clients consume the registered clocks and resets by binding ID from DT.
- The driver imports external clock parents such as `CMN_PLL_NSS_300M`, `CMN_PLL_NSS_375M`, `GCC_GPLL0_OUT_AUX`, and multiple UNIPHY RX/TX clocks, so it sits at the boundary between board-level PLL providers and NSS-local gating/rate control.
- ICC integration is first-class: `icc_ipq5424_nss_hws[]` associates specific clock branches with interconnect master/slave routes so bandwidth voting can activate the right clock paths.
- Runtime PM integration is required before the register block can be safely touched, making this driver dependent on power and bus-clock availability from the platform.

## Risks
- Probe assumes the `"bus"` PM clock exists and is sufficient to access the controller. Missing or misnamed PM clock resources will prevent registration entirely.
- The port RX/TX `freq_multi_tbl` setup relies on accurate UNIPHY parent clocks and divider encodings; integration errors there can yield subtle line-rate mismatches rather than obvious failures.
- ICC node IDs are offset by the locally defined `IPQ_NSSCC_ID`. If the binding-side node numbering changes without corresponding driver updates, interconnect clock associations can silently drift.
- The controller exposes many reset entries with shared registers and individual bits. Bit assignment mistakes would be hard to catch at build time and could reset the wrong datapath block.

## Test/Build Signals
- The file contains normal kernel module and OF match metadata for `qcom,ipq5424-nsscc`, so it participates in standard platform-driver build and autoload flows.
- Runtime-PM and PM-clock setup inside probe are useful operational signals: a successful probe implies the controller can be powered, its bus clock resolved, and its regmap touched.
- No local test harness exists. Validation signals are indirect: successful `qcom_cc_probe()`, correct ICC registration, and functioning NSS/PPE/Ethernet consumers under runtime PM.
