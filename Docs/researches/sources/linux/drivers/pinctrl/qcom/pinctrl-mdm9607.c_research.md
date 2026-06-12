# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-mdm9607.c

## Purpose
This file is the Qualcomm MDM9607 TLMM pin controller description. It does not implement the generic pinctrl/GPIO/IRQ logic itself; instead it enumerates the MDM9607 pins, mux functions, pin groups, register offsets, and OF binding needed by the shared `pinctrl-msm` core.

## Important APIs and Data Structures
- `mdm9607_pins[]` lists 92 physical pins: GPIO 0-79 plus SDC1, SDC2, and QDSD pin groups.
- `DECLARE_MSM_GPIO_PINS`, `PINGROUP`, and `SDC_PINGROUP` generate one-pin GPIO groups and special non-GPIO storage-card groups with the bit positions expected by `struct msm_pingroup`.
- `enum mdm9607_functions` and `mdm9607_functions[]` define the mux IDs and their group-name arrays using `MSM_PIN_FUNCTION`.
- `mdm9607_groups[]` is the authoritative per-group table consumed by the core, with 80 GPIO pingroups and 12 SDC/QDSD-style non-GPIO groups.
- `mdm9607_pinctrl` packages pins, functions, groups, and `.ngpios = 80` into `struct msm_pinctrl_soc_data`.

## Control Flow
Device matching uses `mdm9607_pinctrl_of_match` with compatible `qcom,mdm9607-tlmm`. `mdm9607_pinctrl_probe()` passes `&mdm9607_pinctrl` to `msm_pinctrl_probe()`, which registers the pinctrl device, GPIO chip, and interrupt chip. Module init is via `arch_initcall(mdm9607_pinctrl_init)`, and exit unregisters the platform driver.

## Dependencies
The file includes Linux module, OF, and platform-device headers, plus `pinctrl-msm.h`. Runtime behavior depends on `msm_pinctrl_probe()` and the shared `struct msm_pingroup` and `struct msm_pinctrl_soc_data` contracts. Device-tree consumers must use function and group names exactly as declared in the table arrays.

## Integration Points
The platform driver name is `mdm9607-pinctrl`, and the OF compatible is `qcom,mdm9607-tlmm`. The shared core uses `.ngpios = 80` to expose only GPIO 0-79 through gpiolib while still registering SDC/QDSD groups for pin configuration. Function groups cover BLSP, QDSS, audio, UIM, Ethernet, sensor, LCD, and test/debug signals.

## Risks
Register layout is generated through macros, so incorrect function ordering or bit fields silently misprogram mux, pull, drive, or IRQ settings. The SDC/QDSD groups use negative mux/IRQ bit markers and must not be exposed as GPIOs. The `.ngpios` value must stay aligned with the first 80 GPIO groups, otherwise gpiolib could address non-GPIO storage-card groups.

## Test and Build Signals
Expected build coverage is a kernel build with the Qualcomm pinctrl driver enabled and this platform object selected by the qcom pinctrl Makefile/Kconfig path. Runtime signals are successful probe for `qcom,mdm9607-tlmm`, visible pinctrl groups/functions, GPIO 0-79 registration, and correct muxing of BLSP/SDC/QDSD functions from device tree.
