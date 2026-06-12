# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sc8180x.c

## Purpose

This file is the Qualcomm SC8180x TLMM pin controller driver. It describes the SoC pin inventory, mux functions, GPIO groups, interrupt register layout, wake IRQ routing, and both Device Tree and ACPI binding paths for the shared Qualcomm `msm_pinctrl` core.

## Important APIs and Data Structures

- `sc8180x_tiles` names the three TLMM register tiles: `south`, `east`, and `west`.
- `struct tile_info` plus `sc8180x_tile_info` describe ACPI-only offsets used to split a single firmware memory resource into named tile resources.
- `PINGROUP_OFFSET()` and `PINGROUP()` build `struct msm_pingroup` entries for normal GPIOs. They encode per-pin register offsets, mux/pull/drive/output/interrupt bits, tile selection, and the ten-function mux list with GPIO as function zero.
- `SDC_QDSD_PINGROUP()` describes SD-card special groups that have pull/drive controls but no GPIO interrupt or output-enable fields.
- `UFS_RESET()` describes the UFS reset pseudo-pin with reset output control but no mux or interrupt controls.
- `sc8180x_pins`, `sc8180x_functions`, and `sc8180x_groups` are the main static description arrays consumed by `msm_pinctrl_probe()`.
- `sc8180x_pdc_map` maps TLMM GPIO numbers to PDC wake interrupt numbers.
- `sc8180x_pinctrl` is the Device Tree `struct msm_pinctrl_soc_data`, with tile names, 191 GPIOs, function data, group data, and wake IRQ mappings.
- `sc8180x_acpi_pinctrl` is the ACPI variant. It omits the mux function table, limits `ngpios` to 190, and reserves firmware-owned GPIOs through `sc8180x_acpi_reserved_gpios`.

## Control Flow

Module initialization uses `arch_initcall(sc8180x_pinctrl_init)`, which registers `sc8180x_pinctrl_driver`. Probe calls `device_get_match_data()` to select either the DT or ACPI `msm_pinctrl_soc_data`. Before entering the common pinctrl core, `sc8180x_pinctrl_probe()` calls `sc8180x_pinctrl_add_tile_resources()`.

For Device Tree, `sc8180x_pinctrl_add_tile_resources()` returns immediately because DT is expected to provide separate named tile memory resources. For ACPI, it locates the single memory resource, allocates a replacement resource array, copies non-memory resources, creates one memory resource per TLMM tile using `sc8180x_tile_info`, inserts the new resources into the resource tree, removes the original memory resource, and installs the replacement resource list on the platform device. Probe then calls `msm_pinctrl_probe(pdev, soc_data)`.

## Dependencies

The driver depends on Linux platform-driver, OF, module, resource, and device matching APIs, plus the Qualcomm shared `pinctrl-msm.h` implementation. It relies on the common MSM pinctrl core for pin registration, mux selection, GPIO registration, interrupt handling, wake IRQ setup, and suspend/resume behavior.

## Integration Points

- Device Tree compatible: `qcom,sc8180x-tlmm`.
- ACPI ID: `QCOM040D`, with driver data pointing to `sc8180x_acpi_pinctrl`.
- Platform driver name: `sc8180x-pinctrl`.
- Register resources are integrated by tile name, so firmware resource names and `sc8180x_tiles` must stay aligned.
- Wakeup integration is through `sc8180x_pdc_map`, consumed by the MSM pinctrl core when GPIO interrupts need wake IRQ translation.
- Special UFS and SDC groups integrate nonstandard TLMM-controlled pins into the same pinctrl group model.

## Risks

- The ACPI resource rewriting path is unusual and can fail if the input resource tree has no memory resource, if tile offsets are wrong, or if resource insertion/removal collides with existing resources.
- GPIO count differs between DT and ACPI variants; off-by-one changes around GPIO 190 can expose invalid pins or hide a real pin.
- The ACPI variant does not expose the function table, so changes to shared group definitions must remain compatible with that restricted mode.
- `PINGROUP_OFFSET()` is used for high-numbered GPIOs with an added register offset; incorrect offsets would silently route control to the wrong TLMM registers.
- Duplicate wake mappings exist for some GPIOs, reflecting hardware routing. Reordering or deduplicating without understanding PDC behavior could break wake handling.

## Test and Build Signals

The file has `MODULE_DEVICE_TABLE()` entries for both ACPI and OF, module description/license metadata, and explicit init/exit registration. Useful validation signals are a successful kernel build with this driver enabled, DT probe against `qcom,sc8180x-tlmm`, ACPI probe through `QCOM040D`, successful mapping of the three named tile resources, and GPIO interrupt wake tests that exercise entries from `sc8180x_pdc_map`.
