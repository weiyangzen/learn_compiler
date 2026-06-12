# Research: sources/linux/tools/lib/python/feat/parse_features.py

## Purpose

`parse_features.py` parses `Documentation/features` architecture support tables and generates ReST-style outputs for per-architecture, per-feature, matrix, or list views.

## Important APIs and Data Structures

The main class is `ParseFeature`. It stores header labels, `status_map`, parsed `data`, maximum column widths, `description_size`, and accumulated `msg`. Important methods include `emit()`, `parse_error()`, `parse_feat_file()`, `parse()`, `output_arch_table()`, `output_feature()`, `matrix_lines()`, `output_matrix()`, and `list_arch_features()`.

## Control Flow

`parse()` recursively glob-walks under the prefix and parses every `arch-support.txt` except the top-level example path. `parse_feat_file()` extracts feature name, Kconfig, description, comments, subsystem, and architecture/status rows, updating width metadata and warning on invalid lines or missing required data. Output methods then sort parsed features by subsystem and name and emit one of several table formats.

## Dependencies

The module depends on `os`, `re`, `sys`, and recursive `glob.iglob`. It does not depend on other local Python modules.

## Integration Points

The parser is a library component for documentation tooling that needs feature support matrices. Its output strings are already formatted as ReST-ish text or kernel-style feature lists for callers to print or write.

## Risks

The parser expects a specific comment/table shape in `arch-support.txt`; malformed rows only warn and may leave features incomplete. Column width calculations happen during parsing, so output correctness depends on parsing all files before generating tables. Status sorting treats unknown statuses as low priority.

## Test and Build Signals

Signals include warnings for missing required fields, parsed data containing subsystem/Kconfig/description/table entries, generated per-architecture tables with sorted features, matrix output grouped by subsystem, and conversion of `..` status to `---` or `Not compatible` depending on output mode.
