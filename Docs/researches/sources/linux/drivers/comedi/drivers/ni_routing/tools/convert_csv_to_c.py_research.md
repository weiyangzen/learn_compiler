# Research: sources/linux/drivers/comedi/drivers/ni_routing/tools/convert_csv_to_c.py

## Purpose

This script is the main code generator for NI routing data. It reads CSV route sheets and emits the generated C sources, extern headers, and driver Makefile fragments for both family route-value tables and device-specific route lists.

## Important APIs/data structures

- `c_to_o()` maps a generated `.c` path into a Makefile object-file line.
- `routedict_to_structinit_single()` converts one route-value CSV mapping into the designated-initializer body of a `struct family_route_values`.
- `routedict_to_routelist_single()` converts one device-route CSV mapping into a `struct ni_device_routes` initializer with sentinel termination.
- `class DeviceRoutes(CSVCollection)` emits `ni_device_routes.c`, per-device `.c` files, `ni_device_routes/all.h`, and `device-route.mk`.
- `class RouteValues(CSVCollection)` emits `ni_route_values.c`, per-family `.c` files, `ni_route_values/all.h`, and `route-values.mk`.
- `save()` in both classes materializes the generated files under `c/`.

## Control flow

The script parses `--route_values` and `--device_routes`. For each selected generator class, it loads CSV sheets through `CSVCollection`, sorts them deterministically, converts the sheet data into C initializer text, writes the per-item translation units, writes the aggregate translation unit and extern header, and finally writes a Makefile fragment listing the generated object files. If neither flag is supplied, the script aborts via `parser.error('nothing to do...')`.

## Dependencies

- `comedi_h` for numeric ordering of signal names via `eval(...)`.
- `CSVCollection` for CSV loading and comment stripping.
- Standard Python modules: `os`, `sys`, `re`, and `argparse`.
- The CSV directory layout expected by the Makefile workflow.

## Integration points

- This is the forward generator used by the tooling Makefile’s `c-files` target.
- It must stay compatible with `convert_c_to_py.c` and `convert_py_to_csv.py` so round-tripping does not reorder or corrupt routes.
- The generated output becomes part of the Comedi build via the emitted `*.mk` fragments.

## Risks

- The script uses `eval()` with symbols from `comedi_h` to sort names numerically; that is practical here but tightly couples CSV spellings to macro/function names.
- Invalid register strings that do not match `V(...)`, `I(...)`, or `U(...)` raise hard errors.
- A small bug exists in `routedict_to_structinit_single()` under `return_name=True`, where it returns `N` even though `N` is undefined; that branch is not used in the observed workflow but is still a maintenance hazard.

## Test/build signals

- Running with both `--route_values --device_routes` is the main end-to-end generation check.
- Deterministic sorting of families, devices, and signal names is a useful diff-stability signal after regeneration.
- The generated `all.h`, aggregate `.c`, and `*.mk` files provide immediate confirmation that both aggregate and per-item outputs were produced.
