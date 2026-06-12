# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-qcs404.c

## Purpose

This file provides the Qualcomm QCS404 TLMM pinctrl SoC description. It enumerates pins, tile names, GPIO mux groups, SD-card special pads, display/audio/network/peripheral functions, and the platform-driver binding needed for the shared Qualcomm MSM pinctrl core to operate QCS404 TLMM hardware.

## Important APIs/Data Structures

- `qcs404_tiles[]` names the register tiles `north`, `south`, and `east`; the tile enum values are stored in each group.
- `qcs404_pins[]` declares 127 pinctrl-visible pins: GPIO 0 through GPIO 119 plus SDC1_RCLK, SDC1_CLK/CMD/DATA, and SDC2_CLK/CMD/DATA.
- `PINGROUP(id, _tile, ...)` creates regular GPIO groups using 0x1000-byte register spacing within a tile and interrupt target value 4.
- `SDC_QDSD_PINGROUP()` creates SDC-only groups fixed to the `SOUTH` tile with mux, GPIO, and IRQ fields disabled.
- `enum qcs404_functions`, many function group arrays, and `qcs404_functions[]` expose a large mux surface: BLSP, HDMI, QDSS, RGB display, I2S, PWM LED, RGMII Ethernet, NFC, SPI LCD, EBI, audio, GCC clocks, WLAN ADC, test/debug, and SD write protect.
- `qcs404_groups[]` is explicitly indexed. Dummy groups keep the group index aligned with pin descriptors even when a GPIO has no usable mux functions.
- `qcs404_pinctrl` packages pins, functions, groups, `.ngpios = 120`, and tile metadata for the common core.

## Control Flow

`qcs404_pinctrl_init()` registers `qcs404_pinctrl_driver` during `arch_initcall()`. A device-tree node compatible with `qcom,qcs404-pinctrl` triggers `qcs404_pinctrl_probe()`, which calls `msm_pinctrl_probe(pdev, &qcs404_pinctrl)`. The shared MSM pinctrl core handles all runtime pinctrl, GPIO, and interrupt operations using the static table data. The exit path unregisters the platform driver.

## Dependencies

The source depends on Linux module, OF, and platform-device infrastructure plus `pinctrl-msm.h`. It relies on the common MSM pinctrl implementation to support tiled register access through `.tiles`/`.ntiles`, interpret each group's `.tile`, register functions/groups, and operate the GPIO and IRQ controller.

## Integration Points

- Device trees bind with `compatible = "qcom,qcs404-pinctrl"`.
- Device-tree pin states reference group strings such as `gpio61`, `sdc1_clk`, or `sdc2_data` and function strings such as `rgmii_tx`, `rgb_data0`, `blsp_uart1`, `pwm_led15`, `hdmi_ddc`, or `i2s_1`.
- `.ngpios = 120` exposes only GPIO 0 through GPIO 119 through gpiolib; SDC pads are pinctrl-only.
- Tile metadata integrates with the common core for multi-region TLMM register mapping.
- Unlike several other Qualcomm TLMM files in this group, this one does not provide a wake IRQ map in its SoC data.

## Risks

- Tile assignment is central to register access. A correct GPIO number with a wrong tile writes the wrong register block.
- The driver has many display, audio, and Ethernet functions with similar names; a mux slot ordering mistake can expose the wrong alternate function to board files.
- Explicit dummy groups are part of the ABI between pin descriptors and group indexes. Removing them can shift subsequent groups.
- SDC pads are fixed to the south tile and are not GPIOs; exposing them through `.ngpios` would be incorrect.
- Absence of a wake map means wake behavior depends on common IRQ support without the extra MPM/PDC mapping used by some other SoCs.

## Test/Build Signals

- Build coverage should catch missing `msm_mux_*` symbols, tile field mismatches, and invalid group initializers.
- Device-tree validation should confirm the QCS404 compatible and only listed group/function names.
- Runtime probe should register `qcs404-pinctrl`, expose 120 GPIOs, and advertise the three tiles.
- Hardware validation should exercise pins from north, south, and east tiles, plus representative BLSP, RGB display, RGMII, I2S/PWM, HDMI, and SDC pad configurations.
