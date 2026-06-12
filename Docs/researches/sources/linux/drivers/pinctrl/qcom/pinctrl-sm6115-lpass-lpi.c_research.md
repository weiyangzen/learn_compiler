# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm6115-lpass-lpi.c

## Purpose
This file is the Qualcomm SM6115 LPASS LPI GPIO pin controller driver. It describes 19 low-power audio GPIO pins and their LPASS mux functions for SoundWire, MI2S/I2S, DMIC, and WSA master clock use. It is separate from the main SM6115 TLMM controller.

## Important APIs/data structures
The driver uses `pinctrl-lpass-lpi.h` and exports `sm6115_lpi_data`, a `struct lpi_pinctrl_variant_data` containing `sm6115_lpi_pins`, `sm6115_groups`, and `sm6115_functions`.

`enum lpass_lpi_functions` defines LPASS mux ids including `LPI_MUX_gpio` and the sentinel `LPI_MUX__`. Function group arrays map each mux to one or more local `"gpioN"` groups. `LPI_PINGROUP()` entries define mux alternatives and slew selector values, with many audio pins using `LPI_NO_SLEW`.

The static tables contain 19 `PINCTRL_PIN()` descriptors, 19 `LPI_PINGROUP()` entries, and 21 `LPI_FUNCTION()` entries.

## Control flow
The driver registers through `module_platform_driver(lpi_pinctrl_driver)`. The OF match table uses compatible `qcom,sm6115-lpass-lpi-pinctrl` and stores `&sm6115_lpi_data` in match data. Probe and remove are provided by the common LPI core through `lpi_pinctrl_probe` and `lpi_pinctrl_remove`.

All runtime operations are handled by the common LPI pinctrl driver after it consumes the variant data.

## Dependencies
The file depends on Linux GPIO, module, and platform-device APIs, plus the Qualcomm LPASS LPI pinctrl core. It requires an LPASS LPI device-tree node with the matching compatible string and register resources.

The function/group names must match audio subsystem DTS users. Signal dependencies include SoundWire TX/RX, quad MI2S, I2S1/I2S2/I2S3, DMIC01/DMIC23, and WSA MCLK.

## Integration points
LPASS and audio device-tree pinctrl states reference local groups `gpio0` through `gpio18`. GPIO0 through GPIO5 carry SoundWire and quad MI2S alternatives, GPIO6 through GPIO17 carry DMIC/I2S alternatives, and GPIO18 carries `wsa_mclk`.

Because this is an LPASS-local controller, GPIO numbering is scoped to the LPI controller and should not be mixed with main SM6115 TLMM GPIO numbering.

## Risks
The main risk is audio routing drift. Several pins have overlapping MI2S, SoundWire, DMIC, and I2S functions; wrong group membership can silently route clocks or data to the wrong pad. Slew selector values are also hardware-specific and should not be copied between variants without checking the LPASS LPI register layout.

This file has fewer functions than SM4250 LPASS LPI and does not include Slimbus, QUP IO, sync-out, or external MCLK variants other than WSA MCLK; DTS files must not assume those SM4250 functions exist on SM6115.

## Test/build signals
Build signals are successful compilation against `pinctrl-lpass-lpi.h` and valid expansion of all LPI macros. Runtime signals include probe for `qcom,sm6115-lpass-lpi-pinctrl`, visible LPI pins/functions, successful application of audio pinctrl states, and functional validation of SoundWire, DMIC, I2S/MI2S, and WSA MCLK paths.
