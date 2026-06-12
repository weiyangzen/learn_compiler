# Research: sources/linux/drivers/clk/qcom/lpass-gfm-sm8250.c

## Purpose
Registers the SM8250 LPASS glitch-free mux clocks for both AON CC and AUDIO CC blocks. Unlike descriptor-based Qualcomm CC drivers, this file manually implements mux clock operations and exports them through onecell providers.

## Important APIs/data structures
- `struct clk_gfm` models each glitch-free mux with a register offset, bitmask, `clk_hw`, and backpointer to mapped state.
- `clk_gfm_get_parent()` and `clk_gfm_set_parent()` directly read/write the MMIO mux bit.
- Clock instances such as `lpass_gfm_va_mclk`, `lpass_gfm_tx_npl`, `lpass_gfm_wsa_mclk`, and `lpass_gfm_rx_npl` define the exported muxes and their parent fw-names.
- `struct lpass_gfm_data` selects between `aoncc_hw_onecell_data` and `audiocc_hw_onecell_data`.
- Runtime PM is integrated with `dev_pm_clk_create()`, `of_pm_clk_add_clks()`, and PM ops using `pm_clk_suspend`/`pm_clk_resume`.

## Control flow
`lpass_gfm_clk_driver_probe()` selects the SoC block data from the OF match table, allocates per-device state, maps the register region, enables runtime PM and PM clocks, imports parent voting clocks from DT, fixes each `clk_gfm` instance to the mapped base address plus its local register offset, registers each `clk_hw`, and finally exposes a onecell provider with `devm_of_clk_add_hw_provider()`.

## Dependencies
- Generic common clock framework rather than Qualcomm `qcom_cc_desc` helpers.
- Runtime PM and PM clock helpers because the mux registers depend on external LPASS voting clocks.
- DT binding IDs from both `qcom,sm8250-lpass-audiocc.h` and `qcom,sm8250-lpass-aoncc.h`.

## Integration points
- Exposes two different provider shapes depending on compatible: AON CC publishes `VA_MCLK` and `TX_NPL`; AUDIO CC publishes `WSA_*` and `RX_*` muxes.
- Consumes parent clocks via firmware names such as `LPASS_CLK_ID_TX_CORE_MCLK` and `LPASS_CLK_ID_WSA_CORE_MCLK`.
- Integrates with platform PM through runtime suspend/resume callbacks.

## Risks
- The implementation writes MMIO directly with `readl()`/`writel()` and assumes single-bit selectors, so any hardware evolution beyond that encoding would require code changes.
- The same mux register is shared by paired clocks in some cases; incorrect parent semantics could affect more than one logical consumer.
- The driver mutates static `clk_gfm` objects by filling `priv` and `gfm_mux`, which assumes one active instance per compatible layout.

## Test/build signals
- Build success requires the two SM8250 LPASS DT binding headers and PM clock support.
- Probe validation includes successful runtime-PM setup, acquisition of LPASS core voting clocks through `of_pm_clk_add_clks()`, successful HW registration, and provider registration.
- Functional testing should confirm glitch-free parent switching on the exported mux clocks.
