# Research: sources/linux/drivers/comedi/drivers/ni_routing/tools/make_blank_csv.py

## Purpose

This script creates a template CSV sheet containing every NI signal name as both a column candidate and a row candidate. It is a convenience tool for starting a new route-value or device-route table from scratch.

## Important APIs/data structures

- `CSV_DIR = 'csv'` selects the output directory.
- `to_csv()` is the only workflow function.
- `value_to_name` from `ni_names.py` provides the full signal-name inventory ordered by numeric value.
- `CSVCollection.source_column_name` is reused for the first-column header to keep the template compatible with the parser.

## Control flow

`to_csv()` ensures `csv/` exists, opens `csv/blank_route_table.csv`, writes a header containing the source column followed by all known NI signal names, and then writes one row per signal with only the leftmost source-name cell populated. The result is a square blank matrix ready for a maintainer to fill in.

## Dependencies

- `ni_names.value_to_name`
- `CSVCollection.source_column_name`
- Python standard library `os`, `csv`, and `os.path`

## Integration points

- Invoked by the tooling Makefile through the `csv-blank` target.
- Produces a file that can be copied or adapted into either `csv/route_values` or `csv/device_routes` inputs for `convert_csv_to_c.py`.
- Shares naming and delimiter conventions with the rest of the tooling stack.

## Risks

- The generated template is intentionally generic, so it does not encode whether a new sheet should represent register values or simple route presence.
- Broad exception handling on directory creation can hide environment problems.
- Template usefulness depends completely on `ni_names.py` staying in sync with the authoritative NI signal enumeration.

## Test/build signals

- Existence of `csv/blank_route_table.csv` with the canonical `Sources / Destinations` header is the primary success signal.
- A quick validation target is that the number and order of signal columns match `value_to_name`.
- Because this file emits no route data, compatibility with the parser is more important than complex functional behavior.
