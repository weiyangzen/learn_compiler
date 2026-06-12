# Research: sources/linux/drivers/pinctrl/visconti/pinctrl-common.h

## Purpose
This header defines the data model and helper macros used by Visconti SoC pinctrl data files and the shared Visconti pinctrl implementation.

## Important APIs/Data Structures
`struct visconti_desc_pin` wraps a `pinctrl_pin_desc` with drive-select and pull-control register offsets and bit shifts. `struct visconti_mux` stores mux register offset, mask, and value. `struct visconti_pin_group` names a group, points to its pins, records pin count, and embeds mux data. `struct visconti_pin_function` maps a function name to group names. `struct visconti_pinctrl_devdata` collects SoC-specific pins, groups, functions, GPIO mux table, and optional unlock callback.

The macros `VISCONTI_PINS`, `VISCONTI_PIN`, `VISCONTI_GROUPS`, `VISCONTI_PIN_GROUP`, and `VISCONTI_PIN_FUNCTION` reduce repeated declarations in SoC files.

## Control Flow
The header has no runtime flow. It shapes compile-time data consumed by `visconti_pinctrl_probe()`. The optional `unlock` function pointer in the devdata creates one runtime callback point after pinctrl registration and before enablement.

## Dependencies
It forward-declares `struct pinctrl_pin_desc` and relies on kernel macros such as `ARRAY_SIZE` and `__stringify` being available through including C files. It declares `visconti_pinctrl_probe()` for platform drivers.

## Integration Points
`pinctrl-tmpv7700.c` uses this header to describe TMPV7700 pins, groups, functions, GPIO mux data, and the unlock routine. `pinctrl-common.c` decodes the resulting structures for pinconf, pinctrl, and pinmux operations.

## Risks
The macros assume naming conventions: pin arrays must be named `<group>_pins`, group-name arrays `<func>_grps`, and generated group names end in `_grp`. Renaming data without matching macro expectations will fail to build or expose mismatched DT group names.

## Test/Build Signals
The main signal is successful compilation of both the common C file and SoC data file. Runtime validation comes indirectly from correct group/function enumeration and successful mux/config requests using data produced by these macros.
