# Research: sources/linux/lib/cmdline.c

## Purpose
`cmdline.c` implements generic helpers for parsing kernel command-line and module option strings.

## Important APIs and Data Structures
- Exported APIs: `get_option()`, `get_options()`, `memparse()`, and `next_arg()`.
- Non-exported public-style helper: `parse_option_str()`.
- Internal helper: `get_range()` expands `M-N` integer ranges.

## Control Flow
`get_option()` parses one signed integer and reports whether it ended at comma or range hyphen. `get_options()` repeatedly calls it, expands ranges, fills `ints[0]` with the count, and supports a validation-only mode when `nints == 0`. `memparse()` parses a number and applies binary K/M/G/T/P/E suffix shifts. `next_arg()` splits one parameter/value pair, handling quotes around arguments and values.

## Dependencies
The file depends on string, ctype, simple numeric parsing, whitespace skipping, and export helpers.

## Integration Points
Used by early boot parameter parsing, module options, and subsystem-specific command-line parsers. The behavior is shared enough that compatibility of odd quoting/range cases matters.

## Risks
- `get_options()` writes `ints[0]` even in validation mode, so callers must pass a valid pointer.
- Range parsing is for positive ranges and stops on descending ranges.
- `memparse()` shifts without overflow reporting.
- `next_arg()` mutates the input string in place and cannot escape embedded quotes.

## Test/Build Signals
- Tests should cover comma lists, ranges, negative values, validation mode, malformed ranges, memory suffixes, overflow-sized memparse values, quoted params, quoted values, and whitespace handling.
- Build users should include declarations from the matching headers to catch signature drift.
