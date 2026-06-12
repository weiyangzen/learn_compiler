# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sc8280xp.c

## Purpose

This file implements the Qualcomm SC8280XP TLMM pin controller description. It exposes the SoC-wide GPIO, mux, interrupt, wakeup, extended GPIO, UFS reset, and SDC special-pin metadata to the common `msm_pinctrl` core.

## Important APIs and Data Structures

- `PINGROUP()` creates normal `struct msm_pingroup` entries. It defines a 0x1000 register stride, control/input/interrupt offsets, mux/pull/drive/output bit positions, interrupt target configuration, and eight mux slots including GPIO.
- `SDC_QDSD_PINGROUP()` describes SDC/QDSD groups that have pull/drive controls but no normal GPIO or interrupt registers.
- `UFS_RESET()` describes UFS reset pins with reset output control and no mux/interrupt fields.
- `sc8280xp_pins` enumerates GPIO pin descriptors.
- `enum sc8280xp_functions` and `sc8280xp_functions` define mux IDs and their group lists.
- `sc8280xp_groups` maps GPIO numbers and special groups to available mux functions and register layouts.
- `sc8280xp_pdc_map` translates GPIO interrupt lines to PDC wake IRQ numbers.
- `sc8280xp_pinctrl` is the `struct msm_pinctrl_soc_data` passed to `msm_pinctrl_probe()`. It sets `ngpios = 230`, wake IRQ metadata, and `egpio_func = 7` for the extended GPIO mux position.

## Control Flow

Initialization uses `arch_initcall(sc8280xp_pinctrl_init)` to register the platform driver. The driver matches Device Tree nodes with `qcom,sc8280xp-tlmm`. On probe, `sc8280xp_pinctrl_probe()` immediately calls `msm_pinctrl_probe(pdev, &sc8280xp_pinctrl)`. The common core then registers pins, groups, functions, GPIO support, and interrupt handling using the static tables.

## Dependencies

The file depends on Linux module, OF, and platform-device APIs and on `pinctrl-msm.h` for MSM pinctrl data structures, pin/function macros, and the common probe path. It assumes the SC8280XP TLMM register layout matches the encoded 0x1000 per-GPIO stride and the extended GPIO presence/enable bit positions in the group macro.

## Integration Points

- Device Tree compatible: `qcom,sc8280xp-tlmm`.
- Platform driver name: `sc8280xp-tlmm`.
- The MSM pinctrl core consumes `sc8280xp_pinctrl`.
- Wake IRQ handling integrates through `sc8280xp_pdc_map`.
- Extended GPIO support is signaled through `egpio_func = 7` and the per-group `egpio_enable` and `egpio_present` bit positions.
- UFS reset and SDC2 groups are modeled as pinctrl groups so storage-related DT pin states can reference them.

## Risks

- The file is table-heavy; incorrect mux ordering can select a valid but wrong hardware function.
- `egpio_func = 7` must agree with the `PINGROUP()` mux slot placement for all groups that expose `egpio`.
- `ngpios = 230` excludes the special groups after the GPIO range. Changing descriptor or group ordering without updating this boundary would affect GPIO registration.
- Wake IRQ mappings are hard-coded and numerous; wrong GPIO-to-PDC pairs mainly show up during suspend/resume or wake testing.
- UFS and SDC groups use nonstandard register layouts with disabled interrupt fields, so they need separate validation from ordinary GPIOs.

## Test and Build Signals

The file provides OF module metadata, module description/license metadata, and explicit arch init plus module exit paths. Build validation covers macro expansion and table references. Runtime signals include successful probe of `qcom,sc8280xp-tlmm`, pinctrl group/function enumeration, GPIO interrupt tests, wake-from-suspend tests using `sc8280xp_pdc_map`, extended GPIO mode tests, and storage pin state validation for UFS reset and SDC2 groups.
