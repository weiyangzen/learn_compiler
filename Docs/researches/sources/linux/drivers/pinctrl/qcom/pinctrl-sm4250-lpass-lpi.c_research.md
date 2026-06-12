# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm4250-lpass-lpi.c

## Purpose
This file is the Qualcomm SM4250 LPASS LPI GPIO pin controller driver. It describes the low-power audio subsystem pin controller rather than the main TLMM block. The table exposes 27 LPI GPIO pins and their audio, SoundWire, Slimbus, QUP, DMIC, I2S, MI2S, sync, and external master-clock mux options to the shared `pinctrl-lpass-lpi` core.

## Important APIs/data structures
The file includes `pinctrl-lpass-lpi.h` and populates `struct lpi_pinctrl_variant_data sm4250_lpi_data`. That variant data contains `sm4250_lpi_pins`, `sm4250_groups`, and `sm4250_functions`.

`enum lpass_lpi_functions` defines LPI mux identifiers with `LPI_MUX_gpio` and `LPI_MUX__` sentinel entries. Function group arrays map each mux function name to one or more `"gpioN"` group names. `LPI_PINGROUP()` entries describe the per-pin mux alternatives and slew control selector; several pins use `LPI_NO_SLEW`.

The file defines 27 `PINCTRL_PIN()` descriptors, 26 `struct lpi_pingroup` entries, and 42 `struct lpi_function` entries.

## Control flow
The platform driver is registered with `module_platform_driver(lpi_pinctrl_driver)`. Device-tree matching uses `qcom,sm4250-lpass-lpi-pinctrl`, with `.data = &sm4250_lpi_data`. Probe and remove are the common `lpi_pinctrl_probe` and `lpi_pinctrl_remove` functions supplied by the LPASS LPI core.

At runtime, pinctrl operations flow through the common LPI driver, which interprets the variant data to register pins, functions, groups, and GPIO handling.

## Dependencies
The driver depends on Linux GPIO, module, and platform-device APIs, and on the Qualcomm LPASS LPI pinctrl core. It depends on the device tree providing the LPASS LPI pinctrl resource and compatible string.

The function names are part of the binding surface for audio subsystem device-tree states. They must remain aligned with consumers such as audio codecs, LPASS, SoundWire, Slimbus, I2S, DMIC, and QUP users.

## Integration points
Integration happens through `qcom,sm4250-lpass-lpi-pinctrl`. Audio and low-power subsystem nodes request groups such as `gpio0` through `gpio26` with functions including `swr_tx_*`, `swr_rx_*`, `swr_wsa_*`, `qua_mi2s_*`, `dmic*`, `i2s*`, `slim_*`, `qup_io_*`, `sync_out`, and `ext_mclk*`.

This driver is separate from the SoC TLMM driver, so the same numeric GPIO names are local to the LPASS LPI controller and must not be confused with main TLMM GPIOs.

## Risks
Some function groups intentionally share pins, such as DMIC and I2S alternatives on the same GPIOs, and QUP/sync options on GPIO19 through GPIO26. Incorrect group membership can route audio signals to the wrong low-power pin.

`sm4250_lpi_pins` has 27 descriptors but `sm4250_groups` omits GPIO24 as an explicit pingroup while including it in `sync_out_groups`; any consumer expecting direct mux control for GPIO24 should be checked against the common LPI core behavior and binding intent.

## Test/build signals
Build signals are successful compilation against `pinctrl-lpass-lpi.h` and valid `LPI_FUNCTION()`/`LPI_PINGROUP()` expansion. Runtime signals include probe of `qcom,sm4250-lpass-lpi-pinctrl`, visible LPASS LPI groups/functions, successful GPIO registration for the LPI controller, and working audio pinctrl states for SoundWire, I2S/MI2S, DMIC, Slimbus, QUP, and external clocks.
