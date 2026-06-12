# Research: sources/linux/drivers/pinctrl/pinctrl-palmas.c

## Purpose

`pinctrl-palmas.c` implements the pinctrl and pinconf driver for TI Palmas-family PMICs, covering compatible devices such as `ti,palmas-pinctrl`, `ti,tps65913-pinctrl`, and `ti,tps80036-pinctrl`. The hardware pins are PMIC pads rather than SoC GPIO banks, so the driver focuses on selecting primary/secondary pad functions and configuring pull or open-drain attributes through the parent Palmas MFD register interface.

The driver exposes 26 logical pins, a set of named mux functions, and two variant-specific group tables. TPS65913 exposes a smaller set of GPIO pads than TPS80036, while both share the same generic function and configuration infrastructure.

## Important APIs/Data Structures

- `struct palmas_pin_function` maps a function name to the groups that can use it.
- `struct palmas_pctrl_chip_info` is the runtime driver state. It stores the parent `struct palmas`, pinctrl device, current mux option for each group, and the selected variant's pins/functions/groups.
- `struct palmas_pins_pullup_dn_info` describes the register base, offset, mask, and valid normal/pull-up/pull-down values for a mux option.
- `struct palmas_pins_od_info` similarly describes open-drain enable and disable values.
- `struct palmas_pin_info` binds a mux option to optional pull and open-drain metadata.
- `struct palmas_pingroup` describes a single-pin group, its mux register field, and up to four option descriptors.
- `tps65913_pingroups[]` and `tps80036_pingroups[]` are the variant-specific pin group inventories.
- `palmas_pinctrl_desc` registers `palmas_pinctrl_ops`, `palmas_pinmux_ops`, and `palmas_pinconf_ops`.

## Control Flow

Probe starts in `palmas_pinctrl_probe()`. It selects variant data from OF match data when available, reads optional `ti,palmas-enable-dvfs1` and `ti,palmas-enable-dvfs2` booleans, allocates `palmas_pctrl_chip_info`, and obtains the parent MFD state with `dev_get_drvdata(pdev->dev.parent)`. It then fills runtime pointers to the shared pin descriptors, function table, and selected group table.

Before registration, the probe updates DVFS pad routing with `palmas_pinctrl_set_dvfs1()` and `palmas_pinctrl_set_dvfs2()`. These helpers update bits in `PALMAS_PRIMARY_SECONDARY_PAD3`; their return values are not used to stop probe. The driver then calls `palmas_pinctrl_get_pin_mux()` to read current hardware mux fields for every group and cache the active option in `pins_current_opt[]`.

The pinctrl callbacks are simple enumeration helpers. `palmas_pinctrl_get_groups_count()`, `palmas_pinctrl_get_group_name()`, and `palmas_pinctrl_get_group_pins()` expose each `palmas_pingroup`. Function callbacks return rows from `palmas_pin_function[]`, whose entries are generated from `FUNCTION_GROUPS`.

Mux changes are handled by `palmas_pinctrl_set_mux()`. The caller can select direct option functions (`opt0` through `opt3`) or semantic functions such as `gpio`, `pwm`, `simrsti`, or `usb_psel`. The driver searches the requested group's option array for a matching `mux_opt`, validates unsupported combinations, and updates the group mux register field with `palmas_update_bits()`. Groups without mux registers only accept option 0.

Pinconf get/set paths first locate the group containing the requested pin, then use `pins_current_opt[group]` to choose the active `palmas_pin_info`. Bias parameters read or update the associated `pud_info` register field. `PIN_CONFIG_DRIVE_OPEN_DRAIN` reads or updates the associated `od_info` field. Pins or active mux options without the requested metadata return `-ENOTSUPP`.

## Dependencies

The driver depends on the Linux platform, OF, pinctrl, pinmux, pinconf, PM, and Palmas MFD subsystems. All hardware register access goes through parent MFD helpers from `<linux/mfd/palmas.h>`, specifically `palmas_read()` and `palmas_update_bits()`.

It uses generic pin configuration parsing through `pinconf_generic_dt_node_to_map_pin()` and frees maps with `pinctrl_utils_free_map()`. There is no gpiolib registration in this file; GPIO-like PMIC pads are represented only as mux functions and pin configuration options.

## Integration Points

The OF compatible string chooses between `tps65913_pinctrl_data` and `tps80036_pinctrl_data`. The parent Palmas MFD must already be bound and must expose `struct palmas` as the parent device driver data. Device-tree clients can use standard pinctrl states to select function/group combinations and generic pinconf properties for bias and open-drain where the current mux option supports them.

The function list intentionally contains both direct option selectors (`opt0` to `opt3`) and semantic function selectors. This allows board descriptions either to request a raw hardware option or to request a named function that the driver maps back to the proper option index.

## Risks

- `pins_current_opt[]` is indexed by group number but sized by `PALMAS_PIN_NUM`; this is safe for current group counts but depends on group counts not exceeding the pin count.
- Pinconf behavior depends on the cached current mux option. If hardware mux registers are changed outside this driver after probe, pinconf may read or write metadata for the wrong option.
- The DVFS helper return values are ignored in probe, so failed DVFS bit updates do not prevent driver registration.
- Many pull/open-drain capabilities are represented with `-1` sentinel values. A table mistake can cause valid hardware modes to be reported unsupported or unsupported modes to be written.
- The global `palmas_pinctrl_desc.name` is modified during probe. Multiple instances would share that static descriptor object, although Palmas PMIC usage is typically single-instance.

## Test/Build Signals

Compile coverage should include the Palmas MFD headers and pinctrl support. Build failures will most likely indicate missing Palmas register definitions, function enum/table mismatches, or pinctrl API drift.

Runtime smoke tests should verify that the matching compatible selects the expected group count, `palmas_pinctrl_get_pin_mux()` can read every mux register, direct `optN` and semantic function selections write the same hardware field, and bias/open-drain properties work only on groups whose active option has the relevant metadata. Device-tree tests should include both TPS65913 and TPS80036 group inventories and the optional DVFS booleans.
