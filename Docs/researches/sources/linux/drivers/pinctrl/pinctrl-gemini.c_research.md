# Research: sources/linux/drivers/pinctrl/pinctrl-gemini.c

## Purpose
This file implements the Cortina/StorLink Gemini pin controller. It is a group-oriented pinmux driver for two detected chip variants, 3512 and 3516. The driver exposes large static pin/group descriptions, muxes functional groups through global syscon registers, and supports selected pin configuration for GMAC skew delay and group drive strength.

## Important APIs and Data Structures
`struct gemini_pmx` is the controller state: it stores the device, registered pinctrl device, syscon regmap, detected SoC variant flags, flash-pin status, and the variant-specific skew configuration table. `struct gemini_pin_group` describes each mux group with its name, pin array, number of pins, mux `mask`, mux `value`, and optional `driving_mask` in `GLOBAL_IODRIVE`. `struct gemini_pin_conf` maps individual pins to skew-delay register fields.

The important registers are `GLOBAL_WORD_ID`, `GLOBAL_STATUS`, `GLOBAL_IODRIVE`, `GLOBAL_GMAC_CTRL_SKEW`, `GLOBAL_GMAC0_DATA_SKEW`, `GLOBAL_GMAC1_DATA_SKEW`, and especially `GLOBAL_MISC_CTRL`. `GLOBAL_MISC_CTRL` controls muxing with mixed polarity bits: some `*_ENABLE` bits become irreversible when cleared, while flash-related `*_DISABLE` bits become irreversible once set.

Static data dominates the file. Separate pin descriptor arrays, pin arrays, group arrays, and skew config arrays are provided for 3512 and 3516. `gemini_pmx_functions` maps function names such as `ide`, `gmii`, `pci`, `lcd`, `ssp`, `uart`, `nflash`, `pflash`, `sflash`, and `gpio0`-`gpio2` to group-name arrays.

## Control Flow
`gemini_pmx_init()` registers the platform driver at `arch_initcall()` time. Probe allocates `struct gemini_pmx`, obtains a syscon regmap from the parent OF node, reads `GLOBAL_WORD_ID`, and selects either the 3512 or 3516 pin and config tables. Unknown chip IDs fail probe.

Probe then reads `GLOBAL_MISC_CTRL`, logs the boot-time pad state, reads `GLOBAL_STATUS_FLPIN` into `pmx->flash_pin`, and registers the pinctrl device with `devm_pinctrl_register()`.

Group operations are variant-aware. `gemini_get_groups_count()`, `gemini_get_group_name()`, and `gemini_get_group_pins()` switch between 3512 and 3516 group tables. If `flash_pin` is set and the selected group is `pflashgrp`, `gemini_get_group_pins()` returns the extended parallel flash pin array.

Muxing is performed by `gemini_pmx_set_mux()`. It selects the function and group table entry, updates `GLOBAL_MISC_CTRL` with `grp->mask | grp->value`, reads back the register, computes the expected state, and logs errors when hardware refuses a requested transition. Pin skew delay is handled by `gemini_pinconf_get()` and `gemini_pinconf_set()` for `PIN_CONFIG_SKEW_DELAY`. Group drive strength is handled by `gemini_pinconf_group_set()` for groups with a nonzero `driving_mask`, accepting 4, 8, 12, or 16 mA.

## Dependencies
The driver depends on the platform bus, OF matching with `cortina,gemini-pinctrl`, a parent syscon node that can provide a regmap, the pinctrl/pinmux/pinconf core, generic pinconf DT mapping, and regmap update/read operations. It also uses generic string helpers for enabled/disabled debug text.

## Integration Points
Device-tree pin states are parsed with `pinconf_generic_dt_node_to_map_all`, so functions and groups are expected to match the static `gemini_pmx_functions` and group tables. The driver integrates with a parent system controller rather than owning a standalone MMIO resource. Ethernet drivers or board pin states can use `PIN_CONFIG_SKEW_DELAY` on the listed GMAC pins, while board-level pin states can set drive strength on groups with `driving_mask`.

The `flash_pin` status bit changes the effective pin list for parallel flash, which makes boot strapping part of the pinctrl-visible ABI. Debugging also depends on `GLOBAL_MISC_CTRL` readback because the hardware may reject changes due to irreversible pad state.

## Risks
The largest risk is hardware irreversibility. Several mux operations clear enable bits or set disable bits in `GLOBAL_MISC_CTRL`, and the file comments state these transitions cannot always be undone. A wrong pin state can permanently disable pads until reset and can conflict with boot flash selection.

Group tables encode conflict policy manually through `mask` and `value`. Mistakes in these tables can disable unrelated peripherals or fail to disable a conflicting one. The pflash extended-pin behavior depends on `flash_pin` and string matching of the group name, so renamed groups would silently break that special case.

`gemini_pmx_desc` is a static descriptor mutated at probe time to point at the detected variant's pin table. That is acceptable for one controller instance, but it would be fragile in any multi-instance scenario. The function table includes `cir` even though the comment says it is unavailable on 3512; availability is therefore enforced by absent groups rather than by filtering the function list.

## Test and Build Signals
Build coverage should include the platform driver, regmap, syscon, generic pinconf, pinmux, and pinctrl support. Probe-time signals include detection of chip ID `3512` or `3516`, a boot `GLOBAL MISC CTRL` log, the flash-pin status log, and successful pinctrl registration.

Runtime tests should validate group enumeration for both variants, extended pflash pin reporting when `GLOBAL_STATUS_FLPIN` is set, muxing of representative peripheral and GPIO groups, and readback warnings for impossible hardware transitions. Pinconf tests should cover valid and invalid GMAC skew-delay values, unsupported skew pins, valid group drive strengths of 4/8/12/16 mA, and groups without drive-strength support.
