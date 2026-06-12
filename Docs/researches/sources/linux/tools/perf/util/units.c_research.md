# Research: sources/linux/tools/perf/util/units.c

## Purpose
Parses tag-suffixed values and converts numeric units for time/count display.

## Important APIs/Data Structures
- Primary symbols visible in this file: parse_tag, parse_tag_value(), convert_unit_double(), convert_unit(), unit_number__scnprintf(), scnprintf().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Known tags map suffixes to multipliers, conversion helpers scale values based on unit strings, and formatter emits compact K/M/G-style numbers.

## Dependencies
- Direct includes observed in the file: "units.h", <inttypes.h>, <limits.h>, <stdlib.h>, <string.h>, <linux/kernel.h>, <linux/time64.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by option parsing and display code that accepts or prints human-readable units.

## Risks
Suffix matching is simple and case-sensitive in places; overflow and ambiguous units can surprise callers.

## Test/Build Signals
- Check tag parsing, double/integer conversions, boundary values, unknown units, and formatted output widths.
