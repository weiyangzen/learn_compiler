# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtmips.h

## Purpose

This header defines the compact data model used by the mtmips pinctrl common driver and the Ralink/MediaTek MIPS SoC tables. It provides macros to declare functions and groups plus the `mtmips_pinctrl_init()` entry point.

## Important APIs/Data Structures

- `FUNC(name, value, pin_first, pin_count)`: creates an `mtmips_pmx_func` initializer for a contiguous pin range and mux register value.
- `GRP(name, func, mask, shift)`: creates an `mtmips_pmx_group` where GPIO mode uses the same value as the mask.
- `GRP_G(name, func, mask, gpio, shift)`: creates a group with an explicit GPIO mux value.
- `struct mtmips_pmx_func`: function name, mux value, contiguous pin range, generated pin list, group backpointers, and enabled flag.
- `struct mtmips_pmx_group`: group name, mux bit mask/shift, GPIO value, function array, and enabled flag.
- `mtmips_pinctrl_init()`: common initialization function called by platform drivers with a sentinel-terminated group array.

## Control Flow

The header has no executable logic. Its initializers drive the common file's indexing flow: `mtmips_pinctrl_index()` counts groups until `.name == NULL`, flattens each group's function list, and backfills function-to-group indexes. `mtmips_pmx_group_enable()` later reads `.mask`, `.shift`, `.gpio`, and function `.value` fields to update the system-controller mux register.

## Dependencies

- Relies on `ARRAY_SIZE` being available where `GRP`/`GRP_G` are used.
- Uses Linux integer type `u32`, included indirectly by SoC users and common driver includes.
- The init declaration depends on `struct platform_device`.

## Integration Points

- Included by the common driver and by `pinctrl-rt2880.c`, `pinctrl-rt305x.c`, and `pinctrl-rt3883.c`.
- The macros are the binding between compact SoC mux tables and the generic pinctrl operations exported by `pinctrl-mtmips.c`.
- Function and group names are exposed to device tree pinctrl state selection.

## Risks

- `FUNC` only describes contiguous pin ranges, so non-contiguous functions require separate table modeling or cannot be represented accurately.
- `value`, `mask`, and `gpio` are `char` fields in the structs; future wider mux fields would overflow.
- Group arrays must be sentinel-terminated with `{ 0 }`; missing the sentinel would make the common indexer walk past the table.
- The macros do not validate that function pin ranges are contained in their group pin range.

## Test/Build Signals

- Compile-time users should build without initializer warnings.
- Runtime checks are indirect: pinctrl group/function counts must match the static arrays, and selecting each group should program the expected mux bits.
- Table changes should be tested with DTS states that use all declared function names, including the synthetic common `"gpio"` function path.
