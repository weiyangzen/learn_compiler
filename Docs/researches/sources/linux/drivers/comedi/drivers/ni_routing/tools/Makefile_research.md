# Research: sources/linux/drivers/comedi/drivers/ni_routing/tools/Makefile

## Purpose

This Makefile orchestrates the NI routing table generation workflow. It turns kernel headers and existing generated C files into Python/CSV intermediates, and it turns editable CSV sheets back into generated C sources and Makefile fragments.

## Important APIs/data structures

- User-facing targets: `csv-files`, `c-files`, `csv-blank`, `clean-partial`, `clean`, and `everything`.
- `comedi_h.py` is generated from `include/uapi/linux/comedi.h` via `ctypesgen`.
- `convert_c_to_py` is built from `convert_c_to_py.c`.
- `ni_values.py` is produced by running `./convert_c_to_py`.
- `all_cfiles.c` is assembled by concatenating `#include` lines for every route-value and device-route `.c` file.
- `ROUTE_VALUES_SRC` and `DEVICE_ROUTES_SRC` capture the currently generated source sets.

## Control flow

The normal forward-edit flow is: build `comedi_h.py`, compile `convert_c_to_py`, generate `ni_values.py`, then run `convert_py_to_csv.py` to create CSV files. The reverse flow is: use `convert_csv_to_c.py --route_values --device_routes` to regenerate C files from CSVs. `everything` chains the main targets, while the clean targets remove progressively more generated artifacts.

## Dependencies

- `ctypesgen`
- `gcc`
- the UAPI `linux/comedi.h` header tree
- the Python scripts in the same directory
- GNU Make shell execution for generated symlinks and include-list assembly

## Integration points

- Produces the intermediate files consumed by all NI routing generation scripts.
- Emits `linux/comedi.h` as a local symlinked include workaround so `convert_c_to_py.c` can compile without polluting system header search.
- Generates Makefile segments that are meant to be included by the broader Comedi driver build.

## Risks

- Toolchain assumptions are explicit: missing `ctypesgen` or a mismatched `gcc` environment breaks the workflow.
- `all_cfiles.c` is appended with `>>`; if stale content is not removed first, repeated runs can duplicate includes.
- The workflow is intentionally bidirectional, so stale intermediates can mask source-of-truth mistakes if the clean steps are skipped.

## Test/build signals

- `make everything` is the strongest end-to-end signal because it exercises both extraction and regeneration paths.
- `clean-partial` versus `clean` separates incremental from full rebuild validation.
- The Makefile comments document the intended maintenance contract and an abandoned `ctypeslib` path, which is useful when debugging generation issues.
