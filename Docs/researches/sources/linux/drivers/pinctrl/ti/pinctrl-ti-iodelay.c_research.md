# Research: sources/linux/drivers/pinctrl/ti/pinctrl-ti-iodelay.c

## Purpose

This file implements the Texas Instruments DRA7 IO Delay pin configuration driver. It registers a pinctrl device that parses `pinctrl-pin-array` device-tree entries, converts requested agnostic and gnostic delays into hardware coarse/fine delay elements using bootloader calibration registers, and writes the resulting IO delay register values through an MMIO regmap.

## Important APIs/Data Structures

- `struct ti_iodelay_reg_data` describes the hardware register layout: signature, lock/unlock fields, coarse/fine data masks, calibration register offsets, global lock register, per-pin register spacing, and regmap configuration.
- `struct ti_iodelay_reg_values` stores calibration-derived values: reference clock period, coarse/fine reference and delay counts, and computed `cdpe`/`fdpe` delay parameters.
- `struct ti_iodelay_cfg` is one parsed pin configuration row with register `offset`, `a_delay`, and `g_delay`.
- `struct ti_iodelay_pingroup` stores a dynamically parsed group: an array of `ti_iodelay_cfg`, count, and a dummy `PIN_CONFIG_END` config token.
- `struct ti_iodelay_device` is the driver instance, holding device pointers, MMIO/regmap state, pinctrl descriptor/device, pin descriptors, register data, and computed initialization values.
- `ti_iodelay_pinctrl_ops` uses generic pinctrl group helpers and the custom DT parser `ti_iodelay_dt_node_to_map()`.
- `ti_iodelay_pinctrl_pinconf_ops` implements group get/set and optional debugfs group display.
- `dra7_iodelay_data` and `dra7_iodelay_regmap_config` describe the DRA7 register map, including `max_register = 0xd1c`, `reg_start_offset = 0x30`, and `reg_nr_per_pin = 3`.
- `ti_iodelay_of_match[]` matches `"ti,dra7-iodelay"`.

## Control Flow

`module_platform_driver(ti_iodelay_driver)` registers a platform driver named `"ti-iodelay"`. `ti_iodelay_probe()` checks for an OF node, allocates `struct ti_iodelay_device`, obtains match data, maps the MMIO resource, creates a regmap, initializes calibration, allocates pin descriptors, registers the pinctrl device, and enables it.

Initialization unlocks the IO delay region with `ti_iodelay_pinconf_init_dev()`, installs `ti_iodelay_pinconf_deinit_dev()` as a managed cleanup action, reads reference/coarse/fine calibration registers, validates nonzero delay counts, and computes `cdpe` and `fdpe` with `ti_iodelay_compute_dpe()`.

Device-tree parsing starts in `ti_iodelay_dt_node_to_map()`. It counts rows in `pinctrl-pin-array`, allocates a map, group, pins, and config arrays, then loops over each indexed phandle argument. `ti_iodelay_node_iterator()` expects at least three cells per row, stores offset plus two delay values, maps the offset to a pin index with `ti_iodelay_offset_to_pin()`, assigns the pin number, and stores the row config in the pin descriptor's `drv_data`. The parsed group is registered through `pinctrl_generic_add_group()`, and a `PIN_MAP_TYPE_CONFIGS_GROUP` map is returned.

When pinctrl applies a group config, `ti_iodelay_pinconf_group_set()` requires exactly one config and that it equals `PIN_CONFIG_END`, then calls `ti_iodelay_pinconf_set()` for each row. That function calculates coarse/fine elements from `g_delay`, `a_delay`, `cdpe`, and `fdpe`, handles fine overflow by recomputing the total delay, builds the signature/coarse/fine/unlock register value, clamps mask overflow with error logs, and writes the register with `regmap_update_bits()`.

## Dependencies

The file depends on Linux platform, OF, property, regmap, module, MMIO, and pinctrl APIs. It includes pinctrl core and devicetree internals for generic group access and DT parsing helpers. It relies on `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINCONF`, and `REGMAP_MMIO`, which are selected by the sibling Kconfig. Hardware data is currently only supplied for `"ti,dra7-iodelay"`.

## Integration Points

- Device tree: the platform node must match `"ti,dra7-iodelay"` and child states must use `pinctrl-pin-array` with offset, agnostic delay, and gnostic delay cells.
- Pinctrl core: the driver registers pinctrl ops and pinconf ops, creates groups dynamically from DT, and returns config maps for normal pinctrl state application.
- Regmap/MMIO: all register reads/writes go through a regmap created from the platform MMIO resource.
- Debugfs: when `CONFIG_DEBUG_FS` is enabled, pin and group debug callbacks show offsets, delays, and raw register values.
- Managed device lifecycle: devm allocation, managed MMIO mapping, managed regmap creation, managed pinctrl registration, and `devm_add_action_or_reset()` handle cleanup and relocking.

## Risks

- `ti_iodelay_pinconf_set()` intentionally leaves per-pin IO delay values unlocked to support mode changes. The source comments warn this can allow unwanted padconf changes to affect IO delay configuration.
- The TRM recommends programming IO delay only in isolation, but this driver supports glitchy runtime configuration. That is a hardware behavior risk for active signals.
- Offset validation only checks against `max_register`; malformed offsets below `reg_start_offset` could produce unintended pin indexes if not prevented by bindings or caller discipline.
- Delay math uses truncating integer division by design. Small changes in calibration values or requested delays can alter computed coarse/fine elements.
- Mask overflow is logged and clamped, which prevents writing out-of-field bits but may silently produce a shorter or different effective delay.
- The code assumes one bank of registers and DRA7-style three registers per pin.

## Test/Build Signals

Build signals include compiling with `CONFIG_PINCTRL_TI_IODELAY=y` or `m` and the Kconfig-selected generic pinctrl/regmap helpers. Runtime signals include successful probe on `"ti,dra7-iodelay"`, successful global unlock and cleanup relock, nonzero coarse/fine calibration counts, successful parsing of `pinctrl-pin-array`, creation of dynamic groups, and successful application of pinctrl states without `regmap_read()` or `regmap_update_bits()` errors. Debugfs output can confirm per-pin physical offsets, parsed delay values, and raw register contents.
