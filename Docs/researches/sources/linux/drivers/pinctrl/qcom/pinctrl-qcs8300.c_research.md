# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-qcs8300.c

## Purpose

`pinctrl-qcs8300.c` is the Qualcomm QCS8300 TLMM pin controller description. It supplies the generic Qualcomm `pinctrl-msm` core with the SoC-specific pin list, mux function catalog, per-pin register offsets, special UFS/SDC groups, PDC wake interrupt mappings, and eGPIO mux metadata.

## Important APIs/Data Structures

- `PINGROUP()` describes GPIO pins with 12 mux entries: GPIO mode, up to ten alternate functions, and an eGPIO slot. It also fixes the TLMM register layout at `REG_SIZE * id` with standard mux, pull, drive, output-enable, input/output, and interrupt bit positions.
- `SDC_QDSD_PINGROUP()` describes non-GPIO SD card/QDSD pads with pull and drive fields but no mux, GPIO, or interrupt bits.
- `UFS_RESET()` describes the UFS reset pin as an output-capable special group.
- `QUP_I3C()` and I3C offset constants are present as local helper definitions for QUP/I3C metadata, but this file does not wire a QUP register table into the final SoC data.
- `qcs8300_pins[]` enumerates GPIO pins plus special UFS and SDC pins.
- `qcs8300_functions[]` maps mux function names to their allowed group-name arrays using `MSM_PIN_FUNCTION()` and `MSM_GPIO_PIN_FUNCTION()`.
- `qcs8300_groups[]` maps each pin group index to register offsets and mux alternatives.
- `qcs8300_pdc_map[]` maps selected TLMM GPIOs to PDC wake IRQ numbers.
- `qcs8300_pinctrl` is the exported `struct msm_pinctrl_soc_data` consumed by `msm_pinctrl_probe()`. It sets `ngpios = 134` and `egpio_func = 11`.

## Control Flow

The module registers `qcs8300_pinctrl_driver` at `arch_initcall()` time. Device-tree matching on `qcom,qcs8300-tlmm` calls `qcs8300_pinctrl_probe()`, which immediately delegates to `msm_pinctrl_probe(pdev, &qcs8300_pinctrl)`. All functional behavior after probe, including pinctrl registration, GPIO registration, irqchip setup, wakeirq support, and pin configuration operations, is implemented by the shared `pinctrl-msm` core using this file's static tables.

## Dependencies

- Linux platform, module, and OF APIs: `<linux/module.h>`, `<linux/of.h>`, and `<linux/platform_device.h>`.
- Qualcomm common TLMM implementation from `pinctrl-msm.h`.
- Device-tree compatible string `qcom,qcs8300-tlmm`.
- Hardware register layout assumed by the QCS8300 TLMM block and by the generic Qualcomm TLMM register accessors.

## Integration Points

- Device tree selects this driver through the TLMM node compatible.
- `msm_pinctrl_probe()` integrates the data with Linux pinctrl, gpiolib, and interrupt subsystems.
- `qcs8300_pdc_map[]` integrates selected GPIO interrupts with the always-on PDC wakeup interrupt controller.
- eGPIO support is advertised through `egpio_func = 11`, matching the final mux slot in the QCS8300 `PINGROUP()` macro.
- UFS and SDC special groups integrate storage-related pads that do not behave like normal GPIOs.

## Risks

- The static tables are dense and index-sensitive; a mismatch among `PINCTRL_PIN()` numbers, `DECLARE_MSM_GPIO_PINS()` arrays, group indexes, and `ngpios` can expose the wrong pin or corrupt register programming.
- `egpio_func` must stay aligned with the macro's eGPIO mux position. Moving or removing function slots without updating it would break eGPIO selection.
- Wake IRQ mappings are hardware-specific. Incorrect GPIO-to-PDC values can cause missing wakeups or interrupts routed to the wrong wake source.
- Special UFS/SDC groups use different register semantics from GPIO groups, so accidental GPIO-style fields on those entries would be hazardous.

## Test/Build Signals

- Build coverage comes from compiling the Qualcomm pinctrl driver set with this source enabled.
- Useful smoke checks are successful probe on a QCS8300 device tree, visible pinctrl groups/functions in debugfs, working GPIO request/direction/value operations for GPIOs below `ngpios`, storage pin configuration for UFS/SDC, and suspend/resume wake tests for entries in `qcs8300_pdc_map[]`.
- Table-level review should verify that `ARRAY_SIZE(qcs8300_pins)`, `ARRAY_SIZE(qcs8300_groups)`, `ngpios = 134`, and the special groups after GPIO 133 remain intentional.
