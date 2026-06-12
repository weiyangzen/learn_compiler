# Research: sources/linux/drivers/clk/qcom/apcs-msm8916.c

## Purpose
This driver registers the MSM8916 APCS CPU clock mux/divider block. It sits between a safe auxiliary GPLL source and the dedicated A53 PLL so CPU clock rate changes can switch through a temporary safe configuration.

## Important APIs/Data Structures
- `gpll0_a53cc_map[]` maps logical parents onto APCS selector values.
- `pdata[]` names the two parents as `aux`/`gpll0_vote` and `pll`/`a53pll`.
- `a53cc_notifier_cb()` is the safety notifier used during parent PLL reconfiguration.
- `qcom_apcs_msm8916_clk_probe()` allocates and initializes `struct clk_regmap_mux_div`.
- The driver stores the created mux/divider with `platform_set_drvdata()` so remove can unregister the notifier.

## Control Flow
Probe obtains the parent regmap from the APCS parent device, allocates a `clk_regmap_mux_div`, and builds a unique clock name from the parent node unit address. It programs register layout details for offset `0x50`, HID divider fields, source select fields, and the parent map. It then fetches the parent PLL clock from the parent device, registers `a53cc_notifier_cb()` on that clock, and uses `devm_clk_register_regmap()` to register the mux/divider clock as critical and rate-propagating. Finally it exports the clock provider and stores the driver data. On failure after notifier registration, and again on remove, it unregisters the notifier.

## Dependencies
- Common clock framework plus Qualcomm helpers `clk-regmap.h` and `clk-regmap-mux-div.h`.
- A parent device that already exposes the APCS regmap.
- A parent clock retrievable from the parent device, used as `pclk`.
- Kconfig dependency on `QCOM_APCS_IPC || COMPILE_TEST`.

## Integration Points
- Consumes the `a53pll` clock provided by the A53 PLL driver and a voted GPLL auxiliary source.
- Exports the CPU mux clock to OF consumers, enabling CPUfreq and related policy drivers to set rates through the APCS block.
- Relies on the APCS parent device hierarchy rather than its own OF match table.

## Risks
- Probe assumes the parent device and its regmap are already instantiated; if the hierarchy changes, the driver has no fallback path.
- The safe-frequency transition is hardcoded to source `4` and divider `3` for about 400 MHz, so changes in hardware encoding would break rate switching safety.
- The driver name is not OF-matched, which makes platform-device creation and ordering more implicit than the PLL drivers in this subset.

## Test/Build Signals
- Built by `CONFIG_QCOM_CLK_APCS_MSM8916`.
- The code has explicit error paths around regmap lookup, parent clock lookup, notifier registration, clock registration, and provider registration.
- No dedicated tests exist; the operative signal is successful CPU clock registration and stable rate changes during CPUfreq transitions.
