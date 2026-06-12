# Research: sources/linux/drivers/clk/qcom/cambistmclkcc-sm8750.c

## Purpose
This driver is the SM8750 camera BIST/master-clock controller. It is structurally similar to the Kaanapali CAMBIST block but adds an explicit sleep-clock source and uses the Rivian ELU PLL variant.

## Important APIs/Data Structures
- `cam_bist_mclk_cc_pll0` is a Rivian ELU alpha PLL with a two-entry VCO table.
- `ftbl_cam_bist_mclk_cc_mclk0_clk_src[]` defines the shared MCLK rates, including an extra 12 MHz option compared with the Kaanapali variant.
- `cam_bist_mclk_cc_sleep_clk_src` is an additional `clk_rcg2` root dedicated to the sleep clock.
- `cam_bist_mclk_cc_sm8750_clocks[]`, `cam_bist_mclk_cc_sm8750_plls[]`, and `cam_bist_mclk_cc_sm8750_desc` export the provider state.

## Control Flow
The file is also descriptor-driven. Probe delegates to `qcom_cc_probe()` with the SM8750 descriptor. The descriptor covers the regmap shape, the exported MCLK and sleep-clock IDs, the single local PLL, and the critical CBCR array. At runtime the eight MCLK roots all share one parent map between TCXO and PLL outputs, while the sleep clock root uses a separate parent map with only the indexed sleep clock input.

## Dependencies
- Qualcomm common clock controller framework and alpha PLL/RCG/branch helpers.
- DT bindings from `qcom,sm8750-cambistmclkcc.h`.
- Indexed DT parents for interface, TCXO, TCXO_AO, and sleep clock.
- Built as part of `CONFIG_SM_CAMCC_8750`.

## Integration Points
- Built in tandem with `camcc-sm8750.o` under the SM8750 camera Kconfig option, mirroring the Kaanapali split-controller pattern.
- Exports dedicated MCLK and sleep-clock sources that camera BIST or sensor-facing logic can consume separately from the main camera controller.
- Uses `use_rpm = true`, so it fits into the Qualcomm common clock controller/RPM registration path.

## Risks
- Like the Kaanapali version, the file relies heavily on duplicated per-channel declarations; manual edits across the eight MCLK paths are error-prone.
- Only one sleep-clock branch CBCR is marked critical, so any other always-on requirement would have to be encoded elsewhere.
- The extra sleep-clock root adds another parent-map path that must stay synchronized with DT parent ordering.

## Test/Build Signals
- Built when `CONFIG_SM_CAMCC_8750` is enabled, alongside `camcc-sm8750.o`.
- Binds through `compatible = "qcom,sm8750-cambistmclkcc"`.
- No tests are present; successful provider registration and availability of the exported clock IDs are the practical validation signals.
