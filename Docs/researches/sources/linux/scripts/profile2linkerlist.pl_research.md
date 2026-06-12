# Research: sources/linux/scripts/profile2linkerlist.pl

## Purpose
`profile2linkerlist.pl` converts sorted `readprofile` output into linker-script wildcard entries for function text sections.

## Important APIs/Data Structures
It reads stdin and prints lines like `*(.text.function_name)`. The regex extracts an alphanumeric/underscore function token from profile lines.

## Control Flow
For each input line, it captures a function name and prints a section pattern unless the line contains `unknown` or `total`.

## Dependencies
It depends on Perl and expects input shaped like sorted `readprofile` output.

## Integration Points
The output can feed linker scripts to order hot functions or build profiling-informed layouts.

## Risks
The parser is very loose; malformed lines can produce empty or stale capture values. It does not escape function names beyond the simple identifier class.

## Test/Build Signals
Expected output is a list of `.text.<symbol>` wildcard entries, one per profiled function line.
