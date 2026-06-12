# Research: sources/linux/drivers/pinctrl/core.h

## Purpose

This private header defines the core pinctrl subsystem's internal objects and helper prototypes shared by `core.c`, DT parsing, pinmux, pinconf, and pin controller drivers that use generic group helpers.

## Important APIs/Data Structures

`struct pinctrl_dev` represents a registered controller with descriptor, pin radix tree, optional group/function radix trees, GPIO ranges, driver data, hog handles, locking, and debugfs root. `struct pinctrl` is a per-consumer handle with states, current state, DT mapping chunks, and a reference count. `struct pinctrl_state` owns a list of settings. `struct pinctrl_setting` stores mux or config state resolved from a mapping. `struct pin_desc` is the per-pin registry entry and, under `CONFIG_PINMUX`, stores mux/GPIO ownership.

The header also defines `struct pinctrl_maps`, generic `struct group_desc`, `PINCTRL_GROUP_DESC`, generic group helper prototypes, lookup helpers, and `for_each_pin_map()`.

## Control Flow

This header has no executable control flow, but it encodes the object graph used at runtime: controllers own pins/groups/ranges; consumers own named states; states own settings; settings point back to the responsible controller. Generic group helpers operate on a controller's group radix tree.

## Dependencies

It depends on kernel lists, mutexes, radix trees, krefs, types, and public pinctrl machine/group declarations. Several fields and helpers are conditional on generic pinctrl/pinmux config options.

## Integration Points

The definitions are consumed by `core.c`, `devicetree.c`, and generic pinmux/pinconf helpers. Some pin controller drivers include this private header to use generic group storage and pin lookup helpers.

## Risks

This is a private ABI inside the pinctrl subsystem, so changes can affect many drivers. Conditional fields mean code must be guarded by the same Kconfig options. Ownership fields in `pin_desc` are software bookkeeping; drivers must still maintain hardware consistency when the core calls into their ops.

## Test/Build Signals

Good signals are successful allmodconfig-style builds across pinmux, pinconf, generic group, and debugfs combinations. Runtime validation comes indirectly through consumers selecting states, pinmux conflict detection, debugfs output, and controller unregister paths.
