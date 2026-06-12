# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-ipq5018.c

## Purpose

This file describes the Qualcomm IPQ5018 TLMM pin controller to the shared Qualcomm MSM pinctrl driver. It is mostly declarative: it lists GPIO pins 0-46, the alternate functions available on each GPIO, and the register bit layout used by the generic `pinctrl-msm` implementation to expose pinmux, pinconf, GPIO, and GPIO interrupt behavior.

## Important APIs/Data Structures

- `PINGROUP(id, ...)` builds each `struct msm_pingroup` entry with a 0x1000-byte per-GPIO register stride, standard TLMM register offsets (`ctl`, `io`, interrupt config/status), mux bit 2, pull bits 0-1, drive bits starting at 6, output-enable bit 9, and interrupt target value 3 for KPSS.
- `ipq5018_pins[]` declares 47 `PINCTRL_PIN()` descriptors named `GPIO_0` through `GPIO_46`.
- `DECLARE_MSM_GPIO_PINS()` emits one-pin arrays consumed by `PINCTRL_PINGROUP()`.
- `enum ipq5018_functions`, `*_groups[]`, and `ipq5018_functions[]` map symbolic mux names such as BLSP, QSPI, SDC1, PCIe, audio, QDSS, WCI/WSI, MDIO/MDC, PWM, and LED functions to the GPIO groups where they can appear.
- `ipq5018_groups[]` is the SoC pin table. Each `PINGROUP()` row ties a GPIO number to up to nine non-GPIO mux alternatives plus GPIO mode.
- `ipq5018_pinctrl` is the `struct msm_pinctrl_soc_data` handed to the common driver, with `.ngpios = 47`.

## Control Flow

The only executable path is platform-driver registration. `arch_initcall(ipq5018_pinctrl_init)` registers `ipq5018_pinctrl_driver`; device-tree matching on `qcom,ipq5018-tlmm` invokes `ipq5018_pinctrl_probe()`, which immediately calls `msm_pinctrl_probe(pdev, &ipq5018_pinctrl)`. Removal unregisters the platform driver through `module_exit()`. All runtime mux/config/IRQ behavior is delegated to the shared MSM pinctrl core using the static tables.

## Dependencies

The file depends on Linux module, OF/mod-device-table, and platform-device infrastructure plus `pinctrl-msm.h` for `struct msm_pingroup`, `struct msm_pinctrl_soc_data`, `PINCTRL_PINGROUP`, `MSM_PIN_FUNCTION`, and the `msm_pinctrl_probe()` entry point. It assumes the IPQ5018 TLMM block uses the standard Qualcomm 0x1000 GPIO register stride and the common interrupt field layout encoded in `PINGROUP()`.

## Integration Points

Device trees bind this driver with `compatible = "qcom,ipq5018-tlmm"`. Peripheral device-tree pinctrl states refer to function and group names exported from `ipq5018_functions[]` and `ipq5018_groups[]`, for example QSPI, SDC1, BLSP serial, PCIe clock/wake, Ethernet MDIO/MDC, audio, QDSS trace, and PWM/LED groups. GPIO consumers and IRQ users integrate indirectly through the gpiochip and irqchip created by `msm_pinctrl_probe()`.

## Risks

Because the file is table-driven, most defects would be incorrect mux ordering, missing groups for a function, or a bad GPIO-to-register mapping. The compound-literal `.funcs` arrays depend on static storage duration from file-scope initializers and must stay aligned with the enum names generated as `msm_mux_*`. Any disagreement with binding documentation or board DTS pin names will surface as failed pinctrl lookup. Interrupt routing is hard-coded to KPSS target value 3, so any IPQ5018 variant with different routing would need a separate table or quirk.

## Test/Build Signals

Useful build signals are successful compilation of this driver together with `drivers/pinctrl/qcom/pinctrl-msm.c`, no enum/function-name mismatches from `msm_mux_*` expansion, and a populated OF module table for `qcom,ipq5018-tlmm`. Runtime smoke signals are successful probe, visible GPIOs 0-46, valid pinctrl state application from board DTS files, and working GPIO interrupt delivery through the common MSM irq path.
