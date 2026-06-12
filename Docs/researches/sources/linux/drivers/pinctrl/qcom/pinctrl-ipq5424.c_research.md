# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-ipq5424.c

## Purpose

This file provides the IPQ5424 TLMM pinctrl data for the common Qualcomm MSM pinctrl framework. It enumerates GPIO pins 0-49, available mux functions, per-pin group definitions, and the register-field positions needed by the shared driver to control pins and GPIO interrupts.

## Important APIs/Data Structures

- `PINGROUP(id, ...)` describes one GPIO's group, mux alternatives, 0x1000 register stride, control/IO/interrupt offsets, and fixed bit positions for mux, pull, drive strength, output enable, input/output value, and interrupt configuration.
- `ipq5424_pins[]` declares GPIO descriptors for 50 pads.
- `enum ipq5424_functions` and the function group arrays define the user-visible pinctrl function names, including SPI, UART/I2C style serial functions, QSPI/SDC, PCIe, audio, QDSS, MDIO/MDC, clocks, PWM, test/debug, and reset output.
- `ipq5424_functions[]` maps function IDs to the groups that support them.
- `ipq5424_groups[]` maps every GPIO group to GPIO mode and up to nine alternate mux modes.
- `ipq5424_pinctrl` packages the table into `struct msm_pinctrl_soc_data`, with `.ngpios = 50`.

## Control Flow

The driver registers at `arch_initcall()` time through `ipq5424_pinctrl_init()`. The platform driver matches `qcom,ipq5424-tlmm` and calls `ipq5424_pinctrl_probe()`, which forwards to `msm_pinctrl_probe(pdev, &ipq5424_pinctrl)`. The exit function unregisters the platform driver. No custom pin operation callbacks are implemented here.

## Dependencies

The file includes Linux module, OF, and platform-device headers and depends on `pinctrl-msm.h` for the Qualcomm pinctrl data structures and common probe routine. Its tables rely on the shared MSM driver to implement pinmux operations, pinconf operations, GPIO chip registration, interrupt support, and device-tree parsing.

## Integration Points

The external binding is `compatible = "qcom,ipq5424-tlmm"`. Board and peripheral DTS nodes consume group names such as `gpio0`-`gpio49` and function names from the IPQ5424 function table. The table connects TLMM pads to storage, serial, PCIe, audio, debug/QDSS, Ethernet management, and PWM/reset use cases. GPIO and IRQ consumers integrate through the common gpiochip/irqchip registration done by `msm_pinctrl_probe()`.

## Risks

This is a declarative hardware table, so pinmux correctness depends on every `PINGROUP()` function position matching the hardware mux encoding. Errors in group lists can make valid functions unavailable to DTS consumers. Shared interrupt target value 3 and fixed bit offsets must match the IPQ5424 TLMM block. The file uses `MODULE_DEVICE_TABLE()` for OF aliases, which should remain present if the driver may be modular.

## Test/Build Signals

Build success validates macro expansion and symbol availability from `pinctrl-msm.h`. Runtime checks should confirm probe on an IPQ5424 TLMM node, registration of 50 GPIOs, pinctrl state application for representative SPI/QSPI/SDC/PCIe/audio/QDSS groups, and functional GPIO input/output plus interrupts. DTS schema or static string checks can catch group/function name mismatches before boot.
