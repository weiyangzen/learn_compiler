# Research: sources/linux/drivers/pinctrl/samsung/pinctrl-exynos-arm64.c

## Purpose

This file provides the Samsung/related ARM64 pin-controller hardware descriptions used by the common Samsung pinctrl driver. It covers Exynos, ExynosAuto, Google GS101, Tesla FSD, and Axis ARTPEC variants by declaring bank types, bank arrays, retention data, controller arrays, and exported OF-match data.

## Important APIs/Data Structures

- Bank-type descriptors include `bank_type_off`, `bank_type_alive`, `exynos5433_bank_type_off`, `exynos7870_bank_type_alive`, `exynos850_bank_type_off`, `exynos8895_bank_type_off`, and `artpec_bank_type_off`.
- `exynos_shared_retention_refcnt` supports shared retention control for SoCs whose multiple controller instances release common pad-retention registers.
- Large `samsung_pin_bank_data` arrays define each controller instance, for example `exynos2200_pin_banks*`, `exynos5433_pin_banks*`, `exynos850_pin_banks*`, `exynosautov920_pin_banks*`, `gs101_pin_*`, `artpec8_pin_banks*`, and `artpec9_pin_banks*`.
- `samsung_retention_data` objects describe PMU retention register groups, including SoC-specific groupings such as Exynos5433 audio/fsys and a `no_retention_data` entry for ExynosAutoV920.
- Exported `samsung_pinctrl_of_match_data` objects include `exynos2200_of_data`, `exynos5433_of_data`, `exynos7_of_data`, `exynos7870_of_data`, `exynos7885_of_data`, `exynos850_of_data`, `exynos8890_of_data`, `exynos8895_of_data`, `exynos9610_of_data`, `exynos9810_of_data`, `exynos990_of_data`, `exynosautov9_of_data`, `exynosautov920_of_data`, `fsd_of_data`, `gs101_of_data`, `artpec8_of_data`, and `artpec9_of_data`.

## Control Flow

- The common Samsung driver matches a DT compatible string to one exported `*_of_data` object and chooses a controller instance by `pinctrl` OF alias.
- Each selected `samsung_pin_ctrl` entry provides the bank array, optional extra memory-resource count, EINT setup callbacks, retention data, and suspend/resume hooks.
- During probe, common code maps each controller resource, copies the bank descriptors, assigns bank nodes, registers pinctrl and gpio chips, and invokes Exynos GPIO/wakeup EINT setup where requested.
- During suspend/resume, common PM code saves generic pin registers and invokes the controller-specific hooks listed here, including `exynos_pinctrl_suspend/resume`, `gs101_pinctrl_suspend/resume`, or `exynosautov920_pinctrl_suspend/resume`.

## Dependencies

- Includes `pinctrl-samsung.h` for the common Samsung pinctrl data structures and exported OF-match declarations.
- Includes `pinctrl-exynos.h` for Exynos bank-construction macros and interrupt/retention callback declarations.
- Depends on Exynos PMU register definitions where retention register arrays are populated.
- Relies on `pinctrl-exynos.c` for EINT IRQ-domain setup, filter programming, wake-mask handling, and retention initialization.

## Integration Points

- `pinctrl-samsung.c` consumes the exported OF data when `CONFIG_PINCTRL_EXYNOS_ARM64` is enabled.
- Bank macros such as `EXYNOS850_PIN_BANK_EINTG`, `EXYNOSV920_PIN_BANK_EINTW`, `GS101_PIN_BANK_EINTG`, and `ARTPEC_PIN_BANK_EINTG` encode the register layout expected by the generic pinctrl and Exynos EINT code.
- `nr_ext_resources` entries for multi-base controllers integrate with the common resource-mapping loop and each bank's `pctl_res_idx`.
- GS101 and ExynosAutoV920 banks exercise newer fields such as explicit EINT control/mask/pend offsets and EINT filter offsets.

## Risks

- This file is mostly declarative but high impact: a single incorrect offset or `pctl_res_idx` can point pinmux writes at the wrong MMIO region.
- ARM64 SoCs have many controller instances; `pinctrl` alias order must match the order of each `samsung_pin_ctrl` array.
- Some bank arrays are non-`__initconst` because they are shared with runtime code; changing storage qualifiers without checking usage can break init/runtime lifetime assumptions.
- GS101 and ExynosAutoV920 use specialized EINT layouts, so reusing older Exynos assumptions for filter or interrupt registers can corrupt unrelated registers.

## Test/Build Signals

- Build signal: compile with `CONFIG_PINCTRL_EXYNOS_ARM64`; all exported OF data must match the extern declarations in `pinctrl-samsung.h`.
- DT signal: compatible strings such as `google,gs101-pinctrl`, `samsung,exynos850-pinctrl`, and `samsung,exynosautov920-pinctrl` should map to the intended `*_of_data`.
- Runtime signal: each enabled controller should register GPIO chips for its bank names and create IRQ domains only for banks marked EINT GPIO or wakeup.
- Power-management signal: suspend/resume should preserve pin state and configure wake masks/filtering according to the `.suspend`, `.resume`, and `.retention_data` selected by the controller.
