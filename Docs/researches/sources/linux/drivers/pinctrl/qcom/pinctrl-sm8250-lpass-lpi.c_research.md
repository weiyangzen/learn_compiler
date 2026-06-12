# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm8250-lpass-lpi.c

## Purpose

This file describes the Qualcomm SM8250 LPASS LPI GPIO pin controller. It is separate from the main SM8250 TLMM controller and covers the low-power audio pins used for SoundWire, DMIC, I2S/MI2S, WSA SoundWire, and GPIO mode.

## Important APIs/data structures

- `enum lpass_lpi_functions` defines the LPASS LPI mux IDs. It includes all supported audio functions, `LPI_MUX_gpio`, and the placeholder `LPI_MUX__`.
- `sm8250_lpi_pins` declares 14 LPASS LPI pins named `gpio0` through `gpio13`.
- Function group arrays such as `swr_tx_data_groups`, `qua_mi2s_data_groups`, `i2s1_data_groups`, and `wsa_swr_data_groups` map each function to the LPI GPIOs that can provide it.
- `sm8250_groups` is the `struct lpi_pingroup` table built with `LPI_PINGROUP`. Each entry records the GPIO number, optional slew register offset, and up to four alternate functions.
- `sm8250_functions` is the `struct lpi_function` table exported to the common LPASS LPI pinctrl layer.
- `sm8250_lpi_data` is the `struct lpi_pinctrl_variant_data` passed through the OF match table to the shared LPI probe.

## Control flow

The `module_platform_driver(lpi_pinctrl_driver)` macro registers the platform driver. A device-tree node with compatible `qcom,sm8250-lpass-lpi-pinctrl` matches `lpi_pinctrl_of_match`, whose `.data` points to `sm8250_lpi_data`. Probe and remove are handled by the shared `lpi_pinctrl_probe` and `lpi_pinctrl_remove` functions from `pinctrl-lpass-lpi.h` and its implementation.

The local table controls only variant data. Pins with hardware slew control pass offsets such as `0`, `2`, `4`, `8`, `10`, `12`, `16`, and `18` into `LPI_PINGROUP`; pins without slew control use `LPI_NO_SLEW`.

## Dependencies

- Linux GPIO, module, and platform-device headers.
- `"pinctrl-lpass-lpi.h"` for `struct lpi_pingroup`, `struct lpi_function`, variant data, `LPI_PINGROUP`, `LPI_FUNCTION`, and common probe/remove.
- Device-tree compatible string `qcom,sm8250-lpass-lpi-pinctrl`.
- Audio subsystem consumers that request the declared LPASS LPI groups and functions in DTS pinctrl states.

## Integration points

- Audio interface nodes use these groups for SoundWire TX/RX, DMIC1-3, I2S1, I2S2, quad MI2S, and WSA SoundWire pin states.
- The GPIO framework is included because the shared LPI pinctrl provider exposes these pins as GPIO-capable lines when configured as GPIO.
- This file complements, but does not replace, `pinctrl-sm8250.c`, which handles main TLMM pins and interrupts.

## Risks

- LPASS LPI function enum order must match the mux values expected by `LPI_PINGROUP` and the shared LPI implementation.
- Shared pins such as `gpio5`, `gpio10`, `gpio11`, `gpio12`, and `gpio13` support multiple audio roles; wrong group/function strings in DTS can select a conflicting audio route.
- `LPI_NO_SLEW` versus a numeric slew offset is hardware-specific. Incorrect slew metadata can break signal integrity tuning or attempt unsupported register writes.
- The file has no wake IRQ or tile metadata; adding those concepts here would be handled by the shared LPI layer, not by the MSM TLMM path.

## Test/build signals

- Compile coverage should catch missing LPI mux enum constants, malformed group initializers, and OF table mistakes.
- Boot tests should verify the platform driver binds to `qcom,sm8250-lpass-lpi-pinctrl` and registers the LPI pinctrl/GPIO provider.
- Audio bring-up should exercise SoundWire, DMIC, and I2S pin states, including shared data pins.
- Pin configuration tests should cover pins with numeric slew offsets and pins marked `LPI_NO_SLEW`.
