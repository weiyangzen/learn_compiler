# Research: sources/linux/scripts/parse-maintainers.pl

## Purpose
`parse-maintainers.pl` sorts and optionally extracts sections from a MAINTAINERS file.

## Important APIs/Data Structures
Options include `--input`, `--output`, `--section`, `--order`, and help. It stores section headers as hash keys and section body pattern lines as values. Sorting helpers are `by_category()` and `by_pattern()`.

## Control Flow
`file_input()` parses the input into sections, preserving preamble under a blank key and validating that non-pattern lines appear only as headers/separators. Regex arguments select sections into a second hash. `alpha_output()` writes remaining and selected sections, optionally sorting pattern lines in preferred maintainer-field order.

## Dependencies
It depends on Perl and `Getopt::Long`.

## Integration Points
It is a maintainer-file refactoring tool for keeping sections alphabetized or moving matched sections into a separate file.

## Risks
Duplicate headers are fatal. Regex arguments are evaluated directly, so broad or invalid patterns can select too much or fail.

## Test/Build Signals
Successful operation writes sorted output and optional extracted section files without modifying the original input.
