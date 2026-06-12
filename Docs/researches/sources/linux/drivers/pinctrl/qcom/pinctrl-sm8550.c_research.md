# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm8550.c

## Purpose
This file provides the Qualcomm SM8550 TLMM pinctrl SoC description. It registers a platform driver for `qcom,sm8550-tlmm` and supplies the shared MSM pinctrl core with SM8550 pins, mux functions, pingroups, GPIO wake interrupt mappings, EGPIO metadata, and special UFS/SDC2 groups. The file is mostly declarative hardware data with one probe wrapper.

## Important APIs and Data Structures
- `PINGROUP(id, f1, ... f9)` creates normal GPIO `struct msm_pingroup` entries. Each row has GPIO plus nine mux slots, 0x1000-byte register spacing, mux bit 2, pull bit 0, drive bit 6, I2C pull bit 13, EGPIO enable/present bits, direction/value bits, and interrupt fields.
- `SDC_QDSD_PINGROUP()` creates SDC2 clock/command/data groups with no mux, GPIO, or interrupt control.
- `UFS_RESET()` creates the special UFS reset pin group at a fixed offset with output bit 0.
- `sm8550_pins[]` declares GPIO descriptors plus special pins for UFS reset and SDC2.
- `enum sm8550_functions`, the `*_groups[]` arrays, and `sm8550_functions[]` form the pinctrl function namespace. The tables cover GPIO/EGPIO and peripheral functions such as AON CCI, camera clocks and CCI, QUP/I2C hub serial engines, QSPI, SDC4 signals, display sync, audio clocks/I2S, PCIe clock requests, UIM, QDSS, QLINK, test/debug functions, USB, and navigation GPIOs.
- `sm8550_groups[]` maps each physical group to its valid mux functions. Entries 0-209 are normal GPIO-style groups, 210 is UFS reset, and 211-213 are SDC2.
- `sm8550_pdc_map[]` maps wake-capable GPIO numbers to PDC interrupt numbers.
- `sm8550_tlmm` collects the arrays for the shared core with `.ngpios = 211` and `.egpio_func = 9`.

## Control Flow
`sm8550_tlmm_init()` registers the platform driver at `arch_initcall` time. Device tree matching calls `sm8550_tlmm_probe()`, which immediately invokes `msm_pinctrl_probe(pdev, &sm8550_tlmm)`. The generic MSM pinctrl implementation then owns registration of pinctrl, pinconf, GPIO, IRQ, and wake handling based on the static data. Module exit unregisters the driver.

## Dependencies
The file uses Linux module, OF, and platform-driver APIs and depends on `pinctrl-msm.h` for all MSM pinctrl structures and helper macros. It depends on the shared driver understanding `.i2c_pull_bit`, EGPIO fields, PDC wake maps, and special groups with disabled mux/IRQ fields.

## Integration Points
The binding string is `qcom,sm8550-tlmm`. Board device trees reference the group names and functions for peripheral pin states. The wake map integrates selected TLMM GPIOs with the PDC. Storage-specific integration is provided by `ufs_reset`, `sdc2_clk`, `sdc2_cmd`, and `sdc2_data`. The EGPIO path is integrated by marking the EGPIO mux index as function slot 9.

## Risks
This driver's correctness is table-sensitive. Numeric mux position is determined by the order in each `PINGROUP()`, so inserting or reordering functions changes hardware programming. `ngpios` excludes UFS and SDC entries even though they are in the group table; changing that boundary would expose non-GPIO groups as GPIO lines. Wake map mistakes affect system wake. The SM8550 table includes many reserved or underscore mux placeholders; replacing placeholders without checking hardware documentation could shift valid functions. I2C pull handling depends on bit 13 being valid for the represented TLMM revision.

## Test and Build Signals
Compile coverage should catch undefined `msm_mux_*` names and structure-field drift against `pinctrl-msm.h`. OF build metadata should include `qcom,sm8550-tlmm` from `MODULE_DEVICE_TABLE`. Runtime signals include successful probe, valid pinctrl state selection for QUP/I2C, camera, display, storage, USB, and audio pins, GPIO direction/value tests on normal GPIOs, interrupt tests on mapped GPIOs, and suspend/resume wake validation through the listed PDC map.
