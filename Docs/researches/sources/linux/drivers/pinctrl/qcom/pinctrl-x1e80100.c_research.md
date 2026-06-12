# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-x1e80100.c

## Purpose
This file describes the Qualcomm X1E80100 TLMM pin controller to the shared MSM pinctrl core. It is a data-driven SoC table containing pins, groups, mux functions, register offsets, GPIO interrupt bit fields, special SDC/UFS groups, and the platform-driver binding.

## Important APIs/Data Structures
- `x1e80100_pins[]` lists GPIO pins and special pins, including UFS reset and SDC2 pins.
- `PINGROUP()` generates normal `struct msm_pingroup` entries with TLMM register offsets at `REG_SIZE * id` and fixed mux, pull, drive, GPIO, and interrupt bit positions.
- `SDC_QDSD_PINGROUP()` and `UFS_RESET()` describe non-standard groups with limited register fields and no normal GPIO interrupt fields.
- `enum x1e80100_functions`, the many `*_groups` arrays, and `x1e80100_functions[]` define the mux namespace used by the MSM core.
- `x1e80100_groups[]` maps each pin/group index to mux slots and register layout; placeholder `_` entries reserve unsupported mux positions.
- `x1e80100_pdc_map[]` lists GPIO-to-PDC wake IRQ mappings, while `x1e80100_pinctrl` packages all SoC data for `msm_pinctrl_probe()`.

## Control Flow
- `arch_initcall(x1e80100_pinctrl_init)` registers the platform driver early in boot.
- Device-tree matching on `qcom,x1e80100-tlmm` invokes `x1e80100_pinctrl_probe()`.
- Probe delegates all operational registration to `msm_pinctrl_probe(pdev, &x1e80100_pinctrl)`.
- Runtime pinctrl, GPIO, and IRQ behavior is handled by the shared MSM core using the tables supplied in this file.
- `module_exit(x1e80100_pinctrl_exit)` unregisters the driver for module unload paths.

## Dependencies
- Includes Linux module, OF, platform-device, and `pinctrl-msm.h`.
- Depends on the shared MSM pinctrl core for parsing the data tables, registering pinctrl/GPIO/IRQ support, and programming TLMM registers.
- Depends on pinctrl macros such as `PINCTRL_PIN()`, `PINCTRL_PINGROUP()`, `MSM_GPIO_PIN_FUNCTION()`, and `MSM_PIN_FUNCTION()`.

## Integration Points
- Device trees bind with `compatible = "qcom,x1e80100-tlmm"`.
- The SoC advertises `.ngpios = 239`, so GPIO exposure stops before UFS reset and SDC2 special pins.
- `.egpio_func = 9` and `egpio_enable`/`egpio_present` bit positions in normal pingroups expose extended GPIO metadata to the shared MSM core.
- The PDC wake map is present but `.nwakeirq_map = 0` due to a local TODO noting that enabling PDC currently breaks GPIO interrupts.
- Peripheral consumers select functions for QUP, I3C, QSPI, QDSS, MDP vsync, USB/eUSB, PCIe clock, audio, camera, TSENSE PWM, and other X1E80100 routes by group/function names.

## Risks
- This file is almost entirely register and mux data; any wrong pin index, function order, or bit offset misprograms TLMM hardware without local logic catching it.
- Dummy `_` mux entries and missing/non-existing groups must stay aligned with pin indices so the pinctrl core sees stable group numbering.
- The wake IRQ table is disabled by `.nwakeirq_map = 0`; systems expecting GPIO wake through PDC will not get it from this table as written.
- `.ngpios = 239` intentionally excludes special pins; changing it could expose UFS/SDC pins as normal GPIOs.
- Special SDC and UFS groups lack normal interrupt/input/output fields, so generic GPIO assumptions do not apply.

## Test/Build Signals
- Build signal: the X1E80100 TLMM driver should compile with the MSM pinctrl core and the corresponding Kconfig/Makefile selection.
- Probe signal: a `qcom,x1e80100-tlmm` node should cause `msm_pinctrl_probe()` to register pins, groups, functions, GPIOs, and IRQ support.
- Functional signal: representative QUP, QSPI, SDC2, UFS reset, USB, PCIe clock, and GPIO functions should select the intended mux slots.
- IRQ signal: normal GPIO interrupt tests should use the per-pingroup interrupt fields; PDC wake mappings should remain inactive until `.nwakeirq_map` is enabled.
- Failure signals include pinctrl lookup failures, impossible mux selections, GPIO range mismatches, and incorrect interrupt behavior caused by table mismatches.
