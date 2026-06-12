# Research: sources/linux/drivers/regulator/wm8994-regulator.c

## Purpose
This file implements LDO regulator support for WM8994-family audio PMIC/MFD devices, including WM8994, WM8958, and WM1811 voltage differences. It registers two LDOs and can use optional GPIO enable controls.

## Important APIs and Data Structures
- `struct wm8994_ldo` stores the registered regulator, parent WM8994 pointer, default consumer supply, and local init data copy.
- `wm8994_ldo1_ops` provides linear voltage selector operations for LDO1.
- `wm8994_ldo2_ops` uses `wm8994_ldo2_list_voltage()` because LDO2 voltage tables differ by chip type.
- `wm8994_ldo_desc[]` and `wm8958_ldo_desc[]` describe WM8994 versus WM8958/WM1811 timing and voltage metadata.
- `wm8994_ldo_default[]` supplies default status-only constraints.

## Control Flow
Probe obtains the parent WM8994, computes the LDO index, allocates state, prepares a default consumer supply name using the parent device name, and optionally obtains an enable GPIO from the parent device using `wlf,ldo1ena` or `wlf,ldo2ena`. It selects default init data when platform init data is absent or when using OF, disables status changes if no GPIO is available, chooses the descriptor table based on chip type, registers the regulator, and stores driver data.

LDO2 voltage listing branches on `wm8994->type`: WM8994 starts at 900 mV, WM8958 starts at 1.0 V, and WM1811 rejects selector 0 and maps the rest from 1.05 V upward.

## Dependencies
- Parent WM8994 MFD core, register definitions, pdata, regmap, and chip type.
- Optional nonexclusive GPIO descriptors for LDO enables.
- Regulator framework selector helpers and GPIO enable handoff.
- Platform data or default init constraints.

## Integration Points
- Platform driver name and alias are `wm8994-ldo`.
- Probe is forced synchronous, matching audio/MFD power sequencing needs.
- Default consumer supplies are `AVDD1` for LDO1 and `DCVDD` for LDO2.
- GPIO descriptors are passed to the regulator core through `config.ena_gpiod`.

## Risks
- `int id = pdev->id % ARRAY_SIZE(pdata->ldo);` references `pdata` in the expression before checking whether `pdata` is NULL; the array size is compile-time but the pattern is fragile.
- Default constraints only allow status changes when a GPIO exists, limiting voltage control unless platform data supplies richer constraints.
- OF probing always uses default init data, ignoring platform-provided LDO init data.
- LDO2 selector validity differs by chip, so shared consumer constraints can be wrong across WM8994, WM8958, and WM1811.

## Test and Build Signals
- Build requires WM8994 MFD, GPIO descriptor, platform device, and regulator support.
- Probe tests should cover WM8994 versus WM8958/WM1811 descriptor selection and optional GPIO absence.
- Voltage tests should validate LDO2 selector mappings for each chip type.
- Power-sequencing tests should verify synchronous probe and GPIO enable handoff behavior.
