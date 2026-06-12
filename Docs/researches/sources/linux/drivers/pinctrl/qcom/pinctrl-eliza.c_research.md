# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-eliza.c

## Purpose
This file describes the QTI Eliza TLMM pin controller for the shared MSM pinctrl core. It defines 186 pins/groups, mux functions, extended GPIO support, wake IRQ mapping, and the `qcom,eliza-tlmm` platform driver.

## Important APIs/Data Structures
- `REG_SIZE` sets the per-GPIO register spacing to `0x1000`.
- `PINGROUP` builds GPIO groups with 12 function slots: GPIO mode, 10 mux alternatives, and an eGPIO slot.
- `SDC_QDSD_PINGROUP` describes SD-card style control groups with pull/drive fields but no GPIO or IRQ operations.
- `UFS_RESET` describes the UFS reset pin as an output-only special group.
- `eliza_pins`, per-pin arrays from `DECLARE_MSM_GPIO_PINS`, `ufs_reset_pins`, `eliza_functions`, `eliza_groups`, and `eliza_pdc_map` are the static hardware description.
- `eliza_tlmm` passes pins, functions, groups, `.ngpios = 186`, wake IRQ mappings, and `.egpio_func = 11` to the MSM core.

## Control Flow
- `eliza_tlmm_init()` registers the platform driver during `arch_initcall`.
- `qcom,eliza-tlmm` OF matching calls `eliza_tlmm_probe()`.
- Probe delegates to `msm_pinctrl_probe(pdev, &eliza_tlmm)`.
- Driver exit unregisters the platform driver through `module_exit`.

## Dependencies
- Includes Linux module, OF, and platform-device headers.
- Depends on `pinctrl-msm.h` for the TLMM data structures, eGPIO fields, wakeirq map support, and shared probe logic.
- Depends on the shared core honoring fields such as `.egpio_enable`, `.egpio_present`, `.intr_wakeup_present_bit`, `.intr_wakeup_enable_bit`, and `.wakeirq_map`.

## Integration Points
- Built from the Makefile entry controlled by `CONFIG_PINCTRL_ELIZA`.
- Device-tree binding uses `compatible = "qcom,eliza-tlmm"`.
- Integrates peripheral pinmux functions for QUP serial engines, I3C IBI, HDMI, DisplayPort hotplug, CCI, QSPI, UIM, SDC1/SDC2, USB, QDSS trace, AOSS CTI, GNSS ADC, and other board signals.
- Wake integration is provided by `eliza_pdc_map`, which maps selected GPIO numbers to PDC interrupt numbers.
- eGPIO integration is advertised through `.egpio_func = 11` and the eGPIO present/enable register bits in each normal pingroup.

## Risks
- The file is almost entirely data tables; wrong pin numbers, group indices, or mux slot positions compile cleanly but break board routing.
- eGPIO uses the last function slot and fixed eGPIO bits. Any mismatch between `.egpio_func`, `PINGROUP` slot ordering, and groups marked with `egpio` can expose wrong behavior.
- Wake IRQ mapping must match hardware/PDC numbering; a bad map affects suspend/resume wake behavior and can be hard to diagnose from build logs.
- Special pins such as `ufs_reset` do not have full GPIO/IRQ fields; treating them as normal GPIOs would be invalid.

## Test/Build Signals
- Build signal: `CONFIG_PINCTRL_ELIZA` should compile with the common MSM pinctrl core.
- Probe signal: a `qcom,eliza-tlmm` node should register pinctrl data for 186 GPIO-capable lines and the UFS reset group.
- Runtime signal: pinctrl state selection for QUP, CCI, HDMI/DP, UIM, SDC, and QDSS functions should resolve all referenced groups.
- Power-management signal: GPIO wake sources listed in `eliza_pdc_map` should wake correctly from suspend.
