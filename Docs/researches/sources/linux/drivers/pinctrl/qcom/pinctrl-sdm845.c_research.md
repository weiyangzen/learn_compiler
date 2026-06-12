# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sdm845.c

## Purpose

This file is the Qualcomm SDM845 TLMM pinctrl driver. It describes the SDM845 pin inventory, mux functions, GPIO group register layout, ACPI restrictions, UFS reset, SDC2 special groups, PDC wake IRQ routing, and dual-edge wake errata metadata for the common MSM pinctrl core.

## Important APIs and Data Structures

- `NORTH`, `SOUTH`, and `EAST` are register base offsets used by group definitions.
- `PINGROUP()` builds normal `struct msm_pingroup` entries with an 11-entry mux list including GPIO, a 0x1000 per-GPIO stride, and standard TLMM bit positions for mux, pull, drive, output, input, and interrupt configuration.
- `SDC_QDSD_PINGROUP()` describes SDC2 special groups that expose pull/drive fields but not normal GPIO interrupt controls.
- `UFS_RESET()` describes the UFS reset group with reset output control and no mux/interrupt controls.
- `sdm845_pins`, `sdm845_functions`, and `sdm845_groups` are the core pin, mux, and group tables.
- `sdm845_acpi_reserved_gpios` reserves firmware-owned GPIOs for ACPI boot.
- `sdm845_pdc_map` maps GPIO interrupt lines to PDC wake IRQs.
- `sdm845_pinctrl` is the Device Tree SoC data with `ngpios = 151`, wake IRQ mappings, and `wakeirq_dual_edge_errata = true`.
- `sdm845_acpi_pinctrl` is the ACPI variant with reserved GPIOs and `ngpios = 150`.

## Control Flow

`arch_initcall(sdm845_pinctrl_init)` registers the platform driver. Probe chooses between two paths: if the device has an OF node, it calls `msm_pinctrl_probe()` with `sdm845_pinctrl`; if it has an ACPI companion, it calls the same common probe with `sdm845_acpi_pinctrl`; otherwise it logs an error and returns `-EINVAL`. Exit unregisters the platform driver.

## Dependencies

The file includes ACPI, module, OF, and platform-device headers and depends on `pinctrl-msm.h` for MSM pinctrl data structures, macros, common probe handling, and `msm_pinctrl_dev_pm_ops`. ACPI matching is guarded with `CONFIG_ACPI`, and the driver uses `ACPI_PTR()` when wiring the ACPI match table.

## Integration Points

- Device Tree compatible: `qcom,sdm845-pinctrl`.
- ACPI ID: `QCOM0217`.
- Platform driver name: `sdm845-pinctrl`.
- Power-management integration uses `msm_pinctrl_dev_pm_ops`.
- Wake integration uses `sdm845_pdc_map`.
- ACPI integration uses `sdm845_acpi_reserved_gpios` and a reduced GPIO count.
- Storage integration uses the UFS reset group and SDC2 special groups.

## Risks

- The DT and ACPI variants intentionally differ. Accidentally sharing wake IRQ data or function data into the ACPI path could expose firmware-owned pins or unsupported controls.
- `ngpios` differs between variants, so GPIO boundary changes need careful review.
- The dual-edge wake erratum flag must stay enabled for affected wake IRQ behavior.
- Register bases are numeric constants; incorrect base selection in a group points valid operations at the wrong TLMM region.
- SDC and UFS groups are not normal GPIOs and have many disabled bit fields, so generic GPIO assumptions do not apply.

## Test and Build Signals

The file provides OF and ACPI module-table metadata, module description/license metadata, arch init plus module exit paths, and a PM ops pointer. Build validation should cover both `CONFIG_ACPI` and non-ACPI configurations. Runtime validation includes DT probe for `qcom,sdm845-pinctrl`, ACPI probe for `QCOM0217`, verification that ACPI-reserved GPIOs are hidden, GPIO interrupt tests, PDC wake and dual-edge wake tests, suspend/resume tests through the PM ops, and storage pinctrl validation for UFS reset and SDC2.
