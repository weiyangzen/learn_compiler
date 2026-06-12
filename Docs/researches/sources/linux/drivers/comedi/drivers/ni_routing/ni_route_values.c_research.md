# Research: sources/linux/drivers/comedi/drivers/ni_routing/ni_route_values.c

## Purpose

This generated file is the top-level family registry for NI route-value tables. It binds the per-family register-encoding matrices into one NULL-terminated list that other routing code can scan.

## Important APIs/data structures

- `const struct family_route_values *const ni_all_route_values[]` is the only exported symbol.
- The array currently contains `&ni_660x_route_values`, `&ni_eseries_route_values`, `&ni_mseries_route_values`, followed by `NULL`.
- Each element points to a `struct family_route_values` defined in the generated family-specific `.c` files.

## Control flow

There is no algorithmic logic here. Control flow is delegated to callers that iterate `ni_all_route_values[]` until the terminating `NULL`, usually to find a matching family name or to serialize the entire route-value corpus.

## Dependencies

- `ni_route_values.h` for `struct family_route_values`.
- `ni_route_values/all.h` for the extern declarations of the family tables.
- Generated family-specific files must stay in sync with the contents of this list.

## Integration points

- This file is the glue between the routing core and the family-specific register-value matrices.
- `tools/convert_c_to_py.c` includes it directly to export all route values into `ni_values.py`.
- The generator in `tools/convert_csv_to_c.py` emits this file from CSV sheets, so it is part of a round-trip editing workflow rather than a hand-maintained registry.

## Risks

- Missing or misordered family entries would silently hide valid families from the runtime and from tooling.
- A stale extern header or missing family object would fail at link time.
- Because the list is generated, manual edits would likely be overwritten on the next regeneration.

## Test/build signals

- The NULL terminator is the key structural invariant and should be preserved by generation.
- Build success requires all referenced family objects to exist and match the declarations in `ni_route_values/all.h`.
- Regeneration through `tools/convert_csv_to_c.py --route_values` is the intended maintenance signal for this file.
