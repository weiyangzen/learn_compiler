# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-qdu1000.c

## Purpose

`pinctrl-qdu1000.c` provides the Qualcomm QDU1000 TLMM pin controller description for the generic `pinctrl-msm` core. It is mostly SoC data: GPIO and special pin descriptors, mux function names, function-to-group mappings, group register offsets, and platform-driver glue.

## Important APIs/Data Structures

- `REG_BASE = 0x100000` and `REG_SIZE = 0x1000` define the GPIO TLMM register address pattern for this SoC.
- `PINGROUP()` describes one GPIO group with ten function slots: GPIO plus nine alternate functions. It encodes the standard QDU1000 register offsets and bit positions for mux, pull, drive, output enable, input/output, and interrupt control.
- `SDC_QDSD_PINGROUP()` describes SDC pads without GPIO or interrupt handling.
- `UFS_RESET()` exists as a special-output group helper, though the group table in this file uses SDC special groups and no UFS reset entry in the final tail.
- `QUP_I3C()` is defined locally, but the final `qdu1000_tlmm` data does not expose QUP I3C mode-offset metadata.
- `qdu1000_pins[]` lists GPIO descriptors and SDC pins.
- `qdu1000_functions[]` lists mux functions via `MSM_PIN_FUNCTION()` and `MSM_GPIO_PIN_FUNCTION()`.
- `qdu1000_groups[]` maps GPIO and SDC group indexes to register programming data.
- `qdu1000_tlmm` is the `struct msm_pinctrl_soc_data` passed to the core and sets `ngpios = 151`.

## Control Flow

The platform driver registers during `arch_initcall()`. A device-tree node with compatible `qcom,qdu1000-tlmm` invokes `qdu1000_tlmm_probe()`, which calls `msm_pinctrl_probe(pdev, &qdu1000_tlmm)`. The shared core performs all Linux pinctrl, GPIO, and interrupt registration from the static tables.

## Dependencies

- Linux module, OF, and platform-device APIs.
- `pinctrl-msm.h` and the shared Qualcomm TLMM implementation.
- Device-tree binding using `qcom,qdu1000-tlmm`.
- Hardware register layout matching `REG_BASE + REG_SIZE * gpio` for GPIOs and the listed SDC offsets.

## Integration Points

- Device-tree pinctrl consumers reference the function and group names declared in this file.
- `msm_pinctrl_probe()` bridges the data into pinctrl and gpiolib.
- SDC groups integrate storage pin drive and pull configuration while not participating as normal GPIOs.
- QUP, QSPI, QLINK, DDR/atest, debug, USB, and timing-related alternate functions are exposed through the mux tables for board device-tree states.

## Risks

- No wakeirq map is supplied, so wake behavior depends on generic interrupt routing or external integration; adding wake support later requires careful GPIO-to-PDC mapping.
- The `REG_BASE` offset is applied to normal GPIO and SDC groups but not to `UFS_RESET()` if that macro were used later; future edits must be consistent with hardware offsets.
- Function enum order, `qdu1000_functions[]`, and `PINGROUP()` mux indexes must remain aligned. A table-only typo can silently program the wrong mux.
- The declared `QUP_I3C()` helper may suggest I3C support metadata that is not actually connected to `qdu1000_tlmm`.

## Test/Build Signals

- Build signal is successful compilation of this file with the Qualcomm pinctrl drivers.
- Runtime smoke tests include probe on a `qcom,qdu1000-tlmm` node, debugfs visibility of groups/functions, GPIO operations for GPIOs below 151, and pinctrl state application for QUP/QSPI/SDC consumers.
- Table checks should confirm the SDC-only groups after GPIO 150 and that `ngpios = 151` excludes those special pads.
