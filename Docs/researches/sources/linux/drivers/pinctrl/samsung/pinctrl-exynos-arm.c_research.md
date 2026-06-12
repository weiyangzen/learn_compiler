# Research: sources/linux/drivers/pinctrl/samsung/pinctrl-exynos-arm.c

## Purpose

This file provides the 32-bit Samsung S5P/Exynos SoC data consumed by the common Samsung pinctrl driver. It describes pin-bank layouts, controller instances, external interrupt capabilities, suspend/resume hooks, and pad-retention registers for S5PV210 and Exynos ARMv7-family controllers.

## Important APIs/Data Structures

- `bank_type_off` and `bank_type_alive` define the standard Exynos register field widths and offsets for normal and alive pin banks.
- `s5pv210_pud_value_init()` maps generic pull-disable/down/up indexes to S5PV210-specific PUD encodings, which differ from the default Exynos values.
- `s5pv210_retention_init()` and `s5pv210_retention_disable()` implement a custom retention control path using the controller `S5P_OTHERS` register rather than the PMU regmap used by newer Exynos data.
- `samsung_pin_bank_data` arrays such as `exynos4210_pin_banks0`, `exynos5420_pin_banks4`, and `s5pv210_pin_bank` enumerate bank names, pin counts, register offsets, and EINT type/offset metadata.
- `samsung_retention_data` instances such as `exynos4_retention_data`, `exynos4_audio_retention_data`, `exynos5420_retention_data`, and `s5pv210_retention_data` describe PMU or local retention release registers.
- Exported `samsung_pinctrl_of_match_data` objects include `s5pv210_of_data`, `exynos3250_of_data`, `exynos4210_of_data`, `exynos4x12_of_data`, `exynos5250_of_data`, `exynos5260_of_data`, `exynos5410_of_data`, and `exynos5420_of_data`.

## Control Flow

- The common Samsung platform driver matches a compatible string to one of this file's exported `*_of_data` objects.
- `samsung_pinctrl_get_soc_data()` selects a controller instance by `pinctrl` OF alias and copies the listed bank descriptors into runtime `struct samsung_pin_bank` objects.
- For controllers that set `.eint_gpio_init` or `.eint_wkup_init`, the common probe later calls `exynos_eint_gpio_init()` and `exynos_eint_wkup_init()` from the Exynos interrupt implementation.
- For controllers that provide `.retention_data`, common probe calls the retention initializer. Most Exynos entries use `exynos_retention_init`; S5PV210 uses `s5pv210_retention_init`.
- During suspend/resume, the common driver invokes the selected `.suspend` and `.resume` callbacks, typically `exynos_pinctrl_suspend()` and `exynos_pinctrl_resume()`, for each bank.

## Dependencies

- Includes `pinctrl-samsung.h` for the common Samsung data model and exported OF-match data type.
- Includes `pinctrl-exynos.h` for Exynos bank macros, retention/interrupt callback declarations, and EINT constants.
- Depends on Exynos PMU register constants from `<linux/soc/samsung/exynos-regs-pmu.h>` for retention register addresses.
- The generated data relies on common probe, DT parsing, pinctrl, gpiolib, and EINT setup implemented in the sibling Samsung files.

## Integration Points

- `pinctrl-samsung.c` references the exported `*_of_data` objects in its OF match table when `CONFIG_PINCTRL_EXYNOS_ARM` is enabled.
- Bank descriptors created with `EXYNOS_PIN_BANK_EINTG`, `EXYNOS_PIN_BANK_EINTW`, and `EXYNOS_PIN_BANK_EINTN` feed the common pinctrl/gpio registration path and the Exynos EINT IRQ-domain setup.
- Retention descriptors integrate with the common PM callbacks and the Exynos retention code so pad state can survive low-power transitions.
- S5PV210-specific pull and retention callbacks override common Exynos defaults while still using the same `struct samsung_pin_ctrl` contract.

## Risks

- Bank arrays are pure hardware description; an incorrect bank name, pin count, EINT offset, or controller split will surface as wrong GPIO numbering, missing IRQs, or invalid DT bank-node binding.
- Retention register lists are power-management critical. Missing a register can leave pads retained after resume; writing the wrong value can affect unrelated PMU state.
- S5PV210 has custom pull encodings and local retention handling, so treating it like later Exynos controllers would silently misprogram hardware.
- Multiple controller instances depend on OF alias numbering. DT aliases must match the order of each `samsung_pin_ctrl` array.

## Test/Build Signals

- Build signal: compile coverage requires `CONFIG_PINCTRL_EXYNOS_ARM`; unresolved exported `*_of_data`, retention, or EINT callback references would fail the Samsung pinctrl object link.
- DT binding signal: compatible strings for S5PV210 and Exynos ARMv7 SoCs must select the intended `*_of_data`, and `pinctrl` aliases must stay within `num_ctrl`.
- Runtime signal: GPIO registration should create chips with bank labels such as `gpa0`, `gpb`, or `gpx3`, and EINT-capable banks should expose IRQ domains.
- Suspend/resume signal: systems using retention data should preserve pin configuration and wakeup EINT behavior across sleep cycles.
