# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8909.c

## Purpose
This file describes the Qualcomm MSM8909 TLMM controller for the shared MSM pinctrl core. It provides the pin list, mux functions, pingroups, SDC/QDSD groups, wake IRQ map, and platform-driver binding for the SoC.

## Important APIs and Data Structures
- `REG_SIZE` and `PINGROUP` define per-GPIO register stride, mux slots, pull/drive/output bits, and interrupt configuration fields for normal GPIO groups.
- `SDC_QDSD_PINGROUP` defines non-GPIO SDC1, SDC2, and QDSD groups with dedicated pull/drive control fields and no IRQ/mux bits.
- `msm8909_pins[]` declares 125 pins: GPIO 0-112 plus SDC/QDSD pins.
- `enum msm8909_functions`, function group arrays, and `msm8909_functions[]` expose 122 mux functions for BLSP, audio, camera, QDSS, UIM, WLAN/BT/FM, clocks, power/status signals, and test functions.
- `msm8909_groups[]` contains the GPIO and special storage-card groups.
- `msm8909_mpm_map[]` maps wake-capable GPIOs to MPM interrupts.
- `msm8909_pinctrl` sets `.ngpios = 113` and attaches the wake map.

## Control Flow
The platform driver registers at `arch_initcall`. OF matching for `qcom,msm8909-tlmm` invokes `msm8909_pinctrl_probe()`, which passes `&msm8909_pinctrl` to `msm_pinctrl_probe()`. The common core handles all pinctrl, GPIO, pinconf, IRQ, wake IRQ, and PM runtime work.

## Dependencies
The file includes module, OF, platform-device headers and `pinctrl-msm.h`. Wake support depends on the common core and a matching wakeup-parent interrupt domain. Function declarations depend on `MSM_PIN_FUNCTION` naming conventions and group arrays defined in the same file.

## Integration Points
The OF compatible is `qcom,msm8909-tlmm`. Device-tree consumers use groups `gpio0`-`gpio112`, `sdc1_*`, `sdc2_*`, and `qdsd_*`, plus function names from `msm8909_functions[]`. The MPM wake map connects selected GPIOs to wake interrupts for suspend/resume scenarios.

## Risks
The table is large and function-dense, so group-name typos or enum/function ordering mistakes can misselect hardware mux values. The SDC/QDSD groups must remain excluded from `.ngpios`. Wake-map drift from hardware or firmware descriptions can make only suspend wake fail, which is harder to catch than normal GPIO IRQ failures.

## Test and Build Signals
Build signals are successful compilation with all generated group arrays and no missing function symbols. Runtime signals are probe on `qcom,msm8909-tlmm`, GPIO 0-112 registration, usable BLSP/audio/QDSS/UIM/WCN mux states, storage-card pin configuration for SDC/QDSD groups, and working MPM wake GPIOs when a wakeup parent is present.
