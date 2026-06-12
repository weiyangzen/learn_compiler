# Research: sources/linux/drivers/comedi/drivers/ni_routing/ni_route_values/all.h

## Purpose

This generated header is the extern aggregation point for all compiled NI family route-value tables. It keeps the top-level registry and any direct consumers from needing to know individual family file names.

## Important APIs/data structures

- Declares:
  `extern const struct family_route_values ni_660x_route_values;`
  `extern const struct family_route_values ni_eseries_route_values;`
  `extern const struct family_route_values ni_mseries_route_values;`
- Includes `../ni_route_values.h`, which supplies the `struct family_route_values` definition.
- Uses a dedicated include guard `_COMEDI_DRIVERS_NI_ROUTING_NI_ROUTE_VALUES_EXTERN_H`.

## Control flow

There is no runtime logic. The header’s role in control flow is at compile and link time: translation units include it to obtain consistent declarations for the family tables, then iterate those objects through `ni_all_route_values[]` or through tooling.

## Dependencies

- `../ni_route_values.h` for the shared route-value structure and macros.
- The matching generated family `.c` files must provide the declared symbols.

## Integration points

- Included by `ni_route_values.c` to build the global family array.
- Included by each family file as part of the generated pattern.
- Emitted by `tools/convert_csv_to_c.py`, so it is coupled to the CSV-to-C generation pass.

## Risks

- If a family file is added or removed without regenerating this header, compile or link failures will follow.
- Manual edits are brittle because the generator treats this file as derived output.
- The header only reflects route-value families, not device-specific route tables, so mixing the two generated trees would be a maintenance error.

## Test/build signals

- Build correctness is binary here: declarations must match definitions exactly.
- The small symbol surface makes this a good smoke-test target after regeneration.
- The header comment explicitly signals that `ni_routing/tools` owns this file’s contents.
