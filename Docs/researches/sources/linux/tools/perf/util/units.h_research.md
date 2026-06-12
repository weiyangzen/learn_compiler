# Research: sources/linux/tools/perf/util/units.h

## Purpose
Declares parse_tag and unit conversion/formatting helpers.

## Important APIs/Data Structures
- Primary symbols visible in this file: parse_tag, parse_tag_value(), convert_unit_double(), convert_unit(), unit_number__scnprintf().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Callers define parse_tag arrays, parse input strings, convert values, and format counts for output.

## Dependencies
- Direct includes observed in the file: <stddef.h>, <linux/types.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Small shared utility surface for command-line parsers and report/stat printers.

## Risks
Tag tables must be NULL-terminated by convention in callers.

## Test/Build Signals
- Compile unit helper users and add parser cases for each caller-defined tag table.
- Review build matrix coverage because this file contains preprocessor-gated paths.
