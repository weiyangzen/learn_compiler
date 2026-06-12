# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-ipq8074.c

## Purpose

This file supplies the Qualcomm IPQ8074 TLMM pin table to the shared MSM pinctrl implementation. It describes GPIO pins 0-69, their alternate mux functions, and the common register bit layout required for pinmux, pin configuration, GPIO operation, and GPIO interrupts.

## Important APIs/Data Structures

- `PINGROUP(id, ...)` creates `struct msm_pingroup` rows with 0x1000 register spacing, standard control/IO/interrupt offsets, mux bit 2, pull bit 0, drive bit 6, output-enable bit 9, and interrupt target value 3.
- `ipq8074_pins[]` declares the 70 GPIO pin descriptors.
- `DECLARE_MSM_GPIO_PINS()` creates one-pin arrays for the `PINCTRL_PINGROUP()` helper.
- `enum ipq8074_functions`, group-name arrays, and `ipq8074_functions[]` expose a broad mux namespace including QPIC, BLSP, MAC source-address signals, QDSS, LED/PWM, audio, PCM, PCIe, SD-card, MDIO/MDC, PTA/WCI/CXC coexistence, TRNG/test, and LDO control signals.
- `ipq8074_groups[]` is the per-GPIO mux table used by the common driver.
- `ipq8074_pinctrl` packages the table with `.ngpios = 70`.

## Control Flow

The driver is registered by `ipq8074_pinctrl_init()` via `arch_initcall()`. The OF match table accepts `qcom,ipq8074-pinctrl`; probe calls `msm_pinctrl_probe(pdev, &ipq8074_pinctrl)`. Module exit unregisters the platform driver. The file does not implement custom pin operation callbacks.

## Dependencies

It includes Linux module, OF, and platform-device headers and depends on `pinctrl-msm.h` for Qualcomm pinctrl data types and the common probe path. The shared MSM driver consumes the static pin, function, and group arrays to register Linux pinctrl, gpiochip, and irqchip interfaces.

## Integration Points

Device-tree integration uses `compatible = "qcom,ipq8074-pinctrl"`. Board DTS files select function/group pairs for QPIC NAND-like interfaces, BLSP serial buses, Ethernet/MAC and MDIO/MDC, PCIe, SD-card signals, audio/PCM, LEDs/PWM, QDSS debug, and WLAN coexistence signals. GPIO and IRQ users access the controller through the common gpiochip/irqchip generated at probe.

## Risks

The mux table has many overlapping functions and uses `NA` placeholders, so function slot order must match hardware mux values exactly. The compatible string is the older `*-pinctrl` form and should not be changed casually. There are no reserved GPIOs or wakeirq maps here, so any board-specific inaccessible pins must be handled elsewhere. Interrupt routing assumes the common newer IPQ target-bit layout and target value 3.

## Test/Build Signals

Build signals include successful macro expansion, no unresolved `msm_mux_*` names, and an emitted OF module table. Runtime checks should confirm probe on `qcom,ipq8074-pinctrl`, 70 GPIO lines registered, successful application of DTS states for QPIC/BLSP/PCIe/MDIO/audio/QDSS groups, and GPIO interrupt tests on representative inputs.
