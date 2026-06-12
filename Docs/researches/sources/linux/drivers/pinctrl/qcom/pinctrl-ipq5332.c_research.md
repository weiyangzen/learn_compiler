# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-ipq5332.c

## Purpose

This file is the Qualcomm IPQ5332 TLMM description for the generic MSM pinctrl driver. It defines the GPIO inventory, alternate functions, group membership, and register-field layout required for IPQ5332 pin muxing, pin configuration, GPIO access, and GPIO interrupt routing.

## Important APIs/Data Structures

- `PINGROUP(id, ...)` creates each `struct msm_pingroup` with standard IPQ-style TLMM offsets: `REG_SIZE * id` for control, `+0x4` for IO, `+0x8` for interrupt config, and `+0xc` for interrupt status.
- `ipq5332_pins[]` declares GPIO pins 0-52.
- `enum ipq5332_functions` defines the mux IDs, with `msm_mux_gpio` as GPIO mode and numerous peripheral functions including BLSP, QUP-like serial, QSPI, SDC, PCIe, MDIO/MDC, MAC, PWM, QDSS, WCI/WSI, CXC, TRNG/PRNG, PLL/test, and reset functions.
- Function-specific `*_groups[]` arrays enumerate which GPIO group names support each function.
- `ipq5332_functions[]` binds mux names to their group lists using `MSM_PIN_FUNCTION()`.
- `ipq5332_groups[]` is the authoritative GPIO-to-function table.
- `ipq5332_pinctrl` is the SoC data block passed to `msm_pinctrl_probe()`, with `.ngpios = 53`.

## Control Flow

Initialization is straightforward: `arch_initcall(ipq5332_pinctrl_init)` registers the platform driver; a matching OF node with `qcom,ipq5332-tlmm` calls `ipq5332_pinctrl_probe()`; the probe passes `ipq5332_pinctrl` to `msm_pinctrl_probe()`. The module exit path unregisters the same platform driver. All pin operations after probe are handled by the common driver.

## Dependencies

This file depends on Linux module/OF/platform-driver support and the Qualcomm shared `pinctrl-msm.h` infrastructure. The table format assumes the common MSM pinctrl driver knows how to consume `struct msm_pingroup` register offsets, function arrays, and interrupt bit positions. `MODULE_DEVICE_TABLE(of, ipq5332_pinctrl_of_match)` exports the OF alias information for module loading.

## Integration Points

Device trees bind with `compatible = "qcom,ipq5332-tlmm"`. Peripheral nodes reference groups named `gpio0` through `gpio52` and function names from `ipq5332_functions[]`. The file integrates with storage controllers through QSPI/SDC groups, networking through MAC/MDIO/MDC groups, PCIe through clock/wake groups, debug through QDSS groups, and serial/audio/control peripherals through the BLSP and related function tables.

## Risks

The primary risk is data accuracy: an incorrect function slot in `PINGROUP()` changes the mux value programmed into hardware. The function enum, group arrays, and `PINGROUP()` arguments must remain synchronized because the C compiler cannot validate that a function is available on the intended pad. GPIO interrupt behavior assumes a uniform interrupt target and bit layout. Because this driver has no local logic, hardware bring-up failures are likely to appear as misrouted pins or missing DTS pinctrl states rather than obvious C-level failures.

## Test/Build Signals

Compile checks should ensure all `msm_mux_*` names resolve and the OF match table is emitted. Runtime signals include successful probe of `qcom,ipq5332-tlmm`, creation of 53 GPIO lines, successful pin state selection for QSPI/SDC/PCIe/MDIO/QUP-like peripherals, and GPIO interrupt tests on representative pads. Static DTS validation should verify that referenced group and function strings exist in this file.
