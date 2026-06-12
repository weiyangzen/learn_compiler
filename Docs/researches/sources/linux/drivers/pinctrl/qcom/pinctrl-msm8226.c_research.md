# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8226.c

## Purpose
This file describes the Qualcomm MSM8226 TLMM pin controller for the shared MSM pinctrl core. It enumerates GPIOs, SDC pins, supported mux functions, register layout, and an MPM wake IRQ map for this SoC.

## Important APIs and Data Structures
- `msm8226_pins[]` declares 123 pins: GPIO 0-116 plus SDC1/SDC2 clock, command, and data groups.
- `PINGROUP` creates GPIO groups with 8 mux slots and standard TLMM register offsets at `0x1000 + 0x10 * id`.
- `SDC_PINGROUP` creates non-GPIO storage-card groups with pull/drive bit positions and disabled mux/IRQ fields.
- `enum msm8226_functions` and `msm8226_functions[]` define mux functions for GPIO, BLSP/GSBI-style interfaces, audio/video, camera, SD, WLAN, and other SoC signals. The file explicitly notes a TODO to add remaining functions and fill out the table further.
- `msm8226_mpm_map[]` maps selected GPIOs to MPM wake IRQs.
- `msm8226_pinctrl` sets `.ngpios = 117`, attaches the wake map, and provides all tables to the common core.

## Control Flow
The platform driver registers at `arch_initcall`. Matching `qcom,msm8226-pinctrl` invokes `msm8226_pinctrl_probe()`, which calls `msm_pinctrl_probe(pdev, &msm8226_pinctrl)`. The common core then handles pinctrl, GPIO, IRQ, wake IRQ, and PM behavior.

## Dependencies
This file includes module, OF, platform-device headers and `pinctrl-msm.h`. Wake behavior depends on the common core consuming `msm_gpio_wakeirq_map` and on device-tree providing a wakeup parent when wake-controller delegation is desired.

## Integration Points
The OF compatible is `qcom,msm8226-pinctrl`. Device-tree pinctrl states reference `gpio0`-`gpio116`, SDC group names, and functions listed in `msm8226_functions[]`. The MPM map lets selected GPIO IRQs act as suspend wake sources through a parent wake interrupt controller.

## Risks
The in-file TODO indicates incomplete mux coverage, so some hardware functions may not be expressible through current tables. SDC groups are present after the GPIO groups and must remain outside `.ngpios`. Wake mappings must match the platform interrupt controller; wrong map entries can break suspend wake without affecting normal GPIO operation.

## Test and Build Signals
Build signals are successful compilation with all group arrays referenced by `MSM_PIN_FUNCTION`. Runtime signals are binding to `qcom,msm8226-pinctrl`, GPIO 0-116 registration, successful SDC pin configuration, and wake-capable GPIOs reaching the MPM/PDC-style parent when configured.
