# Research: sources/linux/drivers/clk/qcom/apss-ipq6018.c

## Purpose
This driver implements the IPQ6018 APSS clock controller around a single alias clock source and core branch. It also conditionally installs a notifier for certain IPQ53xx variants so parent switching happens safely around CPU clock rate changes.

## Important APIs/Data Structures
- `apcs_alias0_clk_src` is a `clk_rcg2` mux source with parents `xo`, `gpll0`, and `pll`.
- `apcs_alias0_core_clk` is the critical downstream branch exported to consumers.
- `apss_ipq6018_clks[]` and `apss_ipq6018_desc` package the clock IDs and regmap configuration.
- `cpu_clk_notifier_fn()` switches the mux parent to `P_GPLL0` before a rate change and back to `P_APSS_PLL_EARLY` afterward.
- `apss_ipq6018_probe()` checks the SoC ID through SMEM and conditionally registers that notifier.

## Control Flow
Probe starts by reading the SoC ID with `qcom_smem_get_soc_id()`. It then obtains the parent regmap and calls `qcom_cc_really_probe()` with the local descriptor to register the alias source and core branch. After registration it switches on the SMEM-reported `soc_id`: only `QCOM_ID_IPQ5332`, `QCOM_ID_IPQ5322`, and `QCOM_ID_IPQ5300` get a dynamically allocated notifier block registered against the alias source clock. That notifier moves the parent to GPLL0 on `PRE_RATE_CHANGE` and restores the PLL parent on `POST_RATE_CHANGE` or `ABORT_RATE_CHANGE`.

## Dependencies
- Qualcomm common clock controller support from `common.h`.
- SMEM access via `linux/soc/qcom/smem.h`.
- Parent regmap from the APSS parent device.
- Kconfig requirements `IPQ_APSS_PLL`, `QCOM_APCS_IPC || COMPILE_TEST`, and `QCOM_SMEM`.

## Integration Points
- Consumes a PLL parent supplied externally as `pll`, plus XO and GPLL0 parent clocks.
- Exports `APCS_ALIAS0_CLK_SRC` and `APCS_ALIAS0_CORE_CLK` using the APSS dt-binding IDs.
- Integrates with SoC identification logic so the safer notifier path is only enabled on scale-capable IPQ53xx derivatives.

## Risks
- The driver name string is `"qcom,apss-ipq6018-clk"` rather than a plain symbolic name, which is unconventional for `platform_driver.driver.name`.
- Notifier registration is conditional on SMEM-reported SoC ID; if firmware reports an unexpected ID, scaling safety may silently not be enabled.
- The file depends on a parent regmap instead of owning its own MMIO resource, which tightens probe ordering constraints.

## Test/Build Signals
- Built by `CONFIG_IPQ_APSS_6018`.
- Uses `qcom_cc_really_probe()` instead of `qcom_cc_probe()`, signaling that the regmap is inherited from a parent block rather than created locally.
- No test harness is present; useful runtime signals are correct clock registration and safe CPU clock transitions on the listed IPQ53xx variants.
