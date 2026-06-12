# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-ipq6018.c

## Purpose

This file defines the Qualcomm IPQ6018 pin controller data for the common MSM pinctrl driver. It covers GPIO pins 0-79 and describes the mux alternatives and register fields needed for IPQ6018 TLMM pinmux, pinconf, GPIO, and GPIO interrupt support.

## Important APIs/Data Structures

- `PINGROUP(id, ...)` builds `struct msm_pingroup` entries with a 0x1000 per-GPIO stride, standard control/IO/interrupt register offsets, mux bit 2, pull bit 0, drive bit 6, output-enable bit 9, and interrupt target value 3.
- `ipq6018_pins[]` declares 80 `PINCTRL_PIN()` descriptors.
- `DECLARE_MSM_GPIO_PINS()` creates one-element pin arrays used by the group descriptors.
- `enum ipq6018_functions`, function group arrays, and `ipq6018_functions[]` define the pinctrl function namespace. Covered functions include BLSP serial ports, PCIe, SD card signals, QDSS trace/debug, Ethernet MDIO/MDC, PTA/WCI/CXC coexistence, TRNG/test clocks, PWM, and TSENS-related pins.
- `ipq6018_groups[]` maps each GPIO group to its GPIO mode and alternate mux selections.
- `ipq6018_pinctrl` packages the SoC data and sets `.ngpios = 80`.

## Control Flow

At boot/module load, `ipq6018_pinctrl_init()` registers the platform driver through `arch_initcall()`. OF matching uses `qcom,ipq6018-pinctrl`; a match calls `ipq6018_pinctrl_probe()`, which passes `ipq6018_pinctrl` to `msm_pinctrl_probe()`. `ipq6018_pinctrl_exit()` unregisters the platform driver. All actual pinctrl, gpiochip, and irqchip operations are supplied by the shared Qualcomm driver.

## Dependencies

The file depends on Linux module, OF, and platform-device APIs and on `pinctrl-msm.h` for Qualcomm-specific pinctrl structures, macros, and `msm_pinctrl_probe()`. It assumes the IPQ6018 TLMM register layout matches the encoded `PINGROUP()` layout for every GPIO.

## Integration Points

The compatible string is `qcom,ipq6018-pinctrl`, not the `*-tlmm` spelling used by some newer IPQ files. Device trees reference group names `gpio0` through `gpio79` and function names exported by `ipq6018_functions[]`. Integration surfaces include BLSP serial controllers, PCIe, SD card detect/write-protect style lines, QDSS trace, Ethernet management, WLAN coexistence, PWM, and GPIO interrupt consumers.

## Risks

The largest risk is mismatch between the mux slot ordering in `PINGROUP()` and the hardware encoding expected by existing board DTS files. The compatible string is part of the ABI and differs from neighboring TLMM drivers, so renaming it would break existing device trees. Interrupt fields are uniform across the table; any nonstandard pad would need separate modeling. Since the source is data-heavy, review should focus on table completeness and consistency rather than local control flow.

## Test/Build Signals

Build should verify all enum/function/group names expand cleanly and that `MODULE_DEVICE_TABLE(of, ipq6018_pinctrl_of_match)` is emitted. Runtime validation should confirm probe via `qcom,ipq6018-pinctrl`, 80 GPIO lines registered, successful pinctrl state changes for BLSP/PCIe/SD/MDIO/QDSS groups, and working GPIO direction/value plus interrupts on representative pads.
