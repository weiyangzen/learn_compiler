# Research: sources/linux/drivers/comedi/drivers/ni_routing/tools/csv_collection.py

## Purpose

This module provides the lightweight CSV loader used by the NI routing generation scripts. It normalizes each CSV file into a nested dictionary keyed by sheet name, source row, and destination column.

## Important APIs/data structures

- `class CSVCollection(dict)` is the only data structure.
- Class constants:
  `delimiter = ';'`
  `quotechar = '"'`
  `source_column_name = 'Sources / Destinations'`
- `__init__(pattern, skip_commented_lines=True, strip_lines=True)` loads all matching CSV files into the dictionary.
- Each entry becomes `{sheet_name: {source_name: {destination_name: cell_value}}}` with empty/commented cells filtered out.

## Control flow

Construction is the entire workflow. The initializer expands the glob pattern, opens each CSV, uses `csv.DictReader` to parse rows, filters columns and cells whose names or contents start with `#` or are empty, strips whitespace when requested, removes rows that collapse to empty dictionaries, and stores the result under the CSV basename.

## Dependencies

- Python standard library modules `os`, `csv`, and `glob`.
- Downstream scripts rely on the exact nested-dictionary shape this class produces.

## Integration points

- `convert_csv_to_c.py` subclasses `CSVCollection` directly for `DeviceRoutes` and `RouteValues`.
- `convert_py_to_csv.py` reuses `source_column_name` so the generated CSV headers match what this parser expects to read back.
- Comment stripping makes human-annotated CSV sheets compatible with automated regeneration.

## Risks

- The parser uses broad truthiness and prefix checks rather than schema validation, so malformed CSVs can sometimes degrade into silently sparse data.
- Because it subclasses `dict`, all loaded data becomes mutable shared state for callers; there is no validation barrier after load.
- The broad file glob means unintended CSV files under the matched directory can be pulled into generation.

## Test/build signals

- Successful round-tripping of commented and whitespace-padded CSV files is the practical test signal for this helper.
- The class’s fixed delimiter and header name are compatibility points that should be validated whenever CSV format changes are considered.
- Empty-row pruning is an important behavior to confirm because it affects generated output size and object counts.
