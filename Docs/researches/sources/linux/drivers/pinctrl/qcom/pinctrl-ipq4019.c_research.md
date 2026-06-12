# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-ipq4019.c

## Purpose
This file describes the Qualcomm IPQ4019 pin controller for the shared MSM pinctrl core. It defines 100 GPIO pins, IPQ4019/QCA mux functions, per-pin groups, open-drain support, register field positions, and the `qcom,ipq4019-pinctrl` platform driver.

## Important APIs/Data Structures
- `ipq4019_pins` declares GPIO pins 0-99.
- `DECLARE_QCA_GPIO_PINS` creates one-pin arrays for each GPIO group.
- `PINGROUP` creates normal GPIO groups with up to 15 function slots using `qca_mux_*` enum values.
- `enum ipq4019_functions`, `ipq4019_functions[]`, and per-function group arrays define mux options for JTAG, BLSP, I2S, LEDs, Ethernet, SDIO, QPIC, Wi-Fi, PCIe, and other IPQ4019 functions.
- `ipq4019_groups` maps each GPIO to its legal function alternatives.
- `ipq4019_pinctrl` passes `.ngpios = 100` and `.pull_no_keeper = true` to the MSM core.

## Control Flow
- `ipq4019_pinctrl_init()` registers the platform driver at `arch_initcall` time.
- Device-tree matching on `qcom,ipq4019-pinctrl` calls `ipq4019_pinctrl_probe()`.
- Probe delegates to `msm_pinctrl_probe(pdev, &ipq4019_pinctrl)`.
- `ipq4019_pinctrl_exit()` unregisters the platform driver at module exit.

## Dependencies
- Includes Linux module, OF, and platform-device headers.
- Depends on `pinctrl-msm.h` for data structures and the shared pinctrl/GPIO/IRQ implementation.
- Depends on the common core supporting `.od_bit = 12` for open-drain control and `.pull_no_keeper = true` for IPQ4019 pull semantics.

## Integration Points
- Built by `CONFIG_PINCTRL_IPQ4019`.
- Device-tree integration uses `compatible = "qcom,ipq4019-pinctrl"`.
- Peripheral integration covers BLSP UART/I2C/SPI, JTAG, I2S/SPDIF, LED lines, MDIO/MDC, RGMII/RMII Ethernet, SDIO, QPIC NAND-style pins, PCIe, PMU, smart-card style signals, Wi-Fi controls, and GPIO mode.
- GPIO and interrupt operations are provided by the MSM core using the register offsets and bit fields embedded in each group.

## Risks
- IPQ4019 uses `qca_mux_*` names rather than `msm_mux_*` or `APQ_MUX_*`; mixing naming families would break compilation or table consistency.
- The wide 15-slot mux table has many `NA` placeholders, so enum order and group slot ordering must remain synchronized.
- `.pull_no_keeper = true` changes pull interpretation; removing it can alter electrical behavior even when mux selection still works.
- Open-drain control is exposed through `.od_bit`; wrong bit placement can break I2C/MDIO-style signals.

## Test/Build Signals
- Build signal: `CONFIG_PINCTRL_IPQ4019` should compile this file with the common MSM pinctrl core.
- Probe signal: a `qcom,ipq4019-pinctrl` node should register 100 GPIO-capable pins.
- Runtime signal: pinctrl states for Ethernet, BLSP, SDIO, QPIC, Wi-Fi, LED, and audio functions should resolve their groups successfully.
- Electrical/IRQ signal: I2C/MDIO open-drain behavior and GPIO interrupt polarity/detection should be validated on hardware or board tests.
