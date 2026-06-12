# Research: sources/linux/drivers/clk/qcom/nsscc-ipq9574.c

## Purpose
This driver implements the NSS clock controller for Qualcomm IPQ9574. It is broader than the IPQ5424 variant: in addition to standard NSS, PPE, port, UNIPHY, and NoC clocks, it also manages a local UBI32 PLL and a larger set of UBI32 core, AXI, AHB, interrupt, UTCM, and XGMAC timing domains.

## Important APIs/Data Structures
- `struct alpha_pll_config ubi32_pll_config`, `struct clk_alpha_pll ubi32_pll_main`, and `struct clk_alpha_pll_postdiv ubi32_pll` define and expose the internal UBI32 PLL used as a parent for multiple NSS/UBI clocks.
- Multiple `parent_map` / `clk_parent_data` arrays capture the differing parent choices for CE, config, crypto, IMEM, UBI, and per-port source clocks. Some maps use external bias PLL clocks, some use the local UBI32 PLL post-divider, and some use UNIPHY receive/transmit parents.
- `struct clk_rcg2` roots cover CE, config, CLC, crypto, HAQ, IMEM, internal config, PPE, UBI, UBI AXI, UBI NC AXI, and six port RX/TX source domains.
- `struct freq_tbl` is used for ordinary rate plans, while `struct freq_multi_tbl` with `freq_conf` tables encodes richer per-port line-rate selections.
- `struct clk_regmap_div` instances provide additional programmable post-dividers for port RX/TX paths, UBI outputs, and XGMAC PTP reference clocks.
- `struct clk_branch` entries gate the large downstream clock graph: NSSNOC links, PPE engines, UBI32 core/fabric clocks, per-port clocks, UNIPHY clocks, and XGMAC PTP references.
- `struct qcom_reset_map nss_cc_ipq9574_resets[]` exports a sizable mix of block resets and aggregate reset bitfields, including PPE full reset, UNIPHY resets, port resets, and EDMA reset.
- `struct qcom_icc_hws_data icc_ipq9574_nss_hws[]` ties selected NSS NoC routes to the corresponding clock branches.

## Control Flow
- The file is primarily declarative, but probe has a custom sequence because this controller owns a programmable PLL:
  1. enable runtime PM,
  2. create PM clock management,
  3. attach the `"bus"` PM clock,
  4. power the device up with `pm_runtime_resume_and_get()`,
  5. map the controller via `qcom_cc_map()`,
  6. program `ubi32_pll_main` with `clk_alpha_pll_configure()`,
  7. register clocks/resets/ICC hardware through `qcom_cc_really_probe()`,
  8. release the runtime-PM reference.
- Unlike the IPQ5424 driver, this file cannot use `qcom_cc_probe()` directly because it needs the intermediate regmap handle to configure the PLL before final registration.
- `nss_cc_ipq9574_desc` supplies regmap, clock, reset, and ICC metadata to the shared Qualcomm CC framework once the PLL has been configured.
- The platform driver sets `.sync_state = icc_sync_state` and runtime PM ops with `pm_clk_suspend`/`pm_clk_resume`, matching the controller’s ICC and PM clock integration requirements.

## Dependencies
- Core Linux facilities for clocks, runtime PM, PM clocks, regmap, and interconnects.
- Qualcomm clock helpers from `clk-alpha-pll.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `common.h`, and `reset.h`.
- Device-tree constants from `dt-bindings/clock/qcom,ipq9574-nsscc.h`, `dt-bindings/reset/qcom,ipq9574-nsscc.h`, and `dt-bindings/interconnect/qcom,ipq9574.h`.
- External providers for XO, bias PLL clocks, GCC GPLL output, and UNIPHY RX/TX clocks, plus the local UBI32 PLL configured by this driver itself.

## Integration Points
- Ethernet/NSS datapath blocks consume the exported branch clocks and reset lines; the large per-port inventory indicates integration with several MAC/PCS/UNIPHY paths.
- The driver bridges external board clocks and internally generated UBI32 PLL output into one clock domain hierarchy, so both DT-described parents and local PLL programming must agree.
- ICC integration is embedded through `icc_ipq9574_nss_hws[]`, allowing bandwidth votes on NSSNOC routes to activate the correct clocks.
- The regmap max register and reset bitfield definitions show that this controller also serves as a reset provider for several grouped datapath blocks, not just a clock provider.

## Risks
- PLL setup is performed at probe time. Incorrect `ubi32_pll_config` values or unexpected firmware preconfiguration can destabilize every downstream UBI32-derived clock.
- The file mixes simple resets and multi-bit aggregate resets in the same `qcom_reset_map` array. Those grouped bitmasks increase the chance of accidental over-reset if a binding ID or bit range drifts.
- The clock tree is large and layered: parent maps, RCG tables, divider clocks, and branches must all align. A single mismatch can surface as incorrect port speeds, broken PTP reference clocks, or NSS fabric instability.
- As with IPQ5424, successful operation depends on runtime PM and the `"bus"` PM clock being available before regmap access.

## Test/Build Signals
- The build signal is conventional kernel platform-driver integration with OF matching for `qcom,ipq9574-nsscc`, module metadata, and shared PM ops.
- The split probe path is itself an integration signal: successful initialization requires PM enablement, PM clock acquisition, regmap mapping, PLL programming, and final clock-controller registration.
- There are no dedicated tests in the file. Practical validation comes from successful probe, stable downstream UBI32/NSS clocks, correct ICC synchronization, and working Ethernet/NSS datapath consumers.
