# Research: sources/linux/drivers/comedi/drivers/ni_routing/ni_route_values.h

## Purpose

This header defines the common data model and encoding helpers for NI route-value tables. It is the contract shared by generated family tables, route-value aggregators, and conversion tooling.

## Important APIs/data structures

- `B(x)` converts a global NI signal constant into a zero-based table index by subtracting `NI_NAMES_BASE`.
- `V(x)`, `I(x)`, and `U(x)` encode route register values as valid/tested, implemented-but-untested, or unimplemented.
- `UNMARK(x)` strips the status bits back to the raw 7-bit register value.
- Under `NI_ROUTE_VALUE_EXTERNAL_CONVERSION`, `MARKED_V`, `MARKED_I`, and `MARKED_U` become available and `register_type` widens from `u8` to `u16` so the export tool can preserve metadata.
- `Gi_SRC(val, subsel)` composes M-series counter-source values with a subselect bit.
- `struct family_route_values` stores a family name and a dense `register_values[NI_NUM_NAMES][NI_NUM_NAMES]` matrix keyed by destination then source.
- `extern const struct family_route_values *const ni_all_route_values[]` publishes the global family list.

## Control flow

This file is declarative, but it shapes control flow elsewhere. Generators populate matrices using `B()`, tools decode marks using the `MARKED_*` macros, and runtime code treats the 2D table as a destination/source lookup matrix.

## Dependencies

- `<linux/comedi.h>` for NI signal constants, `NI_NAMES_BASE`, and `NI_NUM_NAMES`.
- `<linux/types.h>` for `u8` and `u16`.
- External users must define `NI_ROUTE_VALUE_EXTERNAL_CONVERSION` when they need preservation of implementation/test metadata.

## Integration points

- Included by all generated route-value `.c` files.
- Included by `tools/convert_c_to_py.c`, which relies on the widened conversion mode to emit `V/I/U` markings.
- The header comment states it is intended for inclusion by the NI routing implementation, making it the shared ABI between generated data and the routing engine.

## Risks

- The status encoding relies on fixed bit layouts; changing them would break generated tables and tooling together.
- `B(x)` assumes all callers pass values inside the NI name range; bad inputs become bad indexes.
- `Gi_SRC()` embeds family-specific knowledge in a generic header, so misuse outside the intended counter-source paths could misencode routes.

## Test/build signals

- Successful compilation of both kernel code and `convert_c_to_py.c` is an important compatibility signal because they exercise the two `register_type` modes.
- The presence of `MARKED_*` only in conversion mode is a useful test target for tool-only builds.
- Dense array dimensions based on `NI_NUM_NAMES` make out-of-range index assumptions visible during review even though they are not runtime-checked here.
