# Research: sources/linux/scripts/dtc/dt-extract-compatibles

## Purpose
This Python script extracts devicetree compatible strings from C source files or directories. It can print all discovered compatibles or restrict output to compatibles that should correspond to a driver's `of_match_table`.

## Important APIs/Data Structures
Parsing helpers are `parse_of_declare_macros()`, `parse_of_device_id()`, `parse_of_match_table()`, `parse_of_functions()`, `parse_compatibles()`, and `parse_compatibles_to_ignore()`. File traversal uses `glob_without_symlinks()` and `files_to_parse()`. Global `show_filename` controls output format.

## Control Flow
CLI parsing accepts source paths plus `--with-filename` and `--driver-match`. In driver-match mode the script first builds an ignore list from non-driver OF declare macros, then parses each file for matching `of_device_id` entries tied to actual driver match tables. Otherwise it accumulates compatibles from OF declare macros, `of_device_id` structs, and selected OF helper calls.

## Dependencies
It uses Python standard modules `fnmatch`, `os`, `re`, and `argparse`. It reads C source as UTF-8 and uses regular expressions rather than a C parser.

## Integration Points
This tool supports devicetree binding and driver coverage analysis by producing compatible strings from kernel source. It can recurse over directories while ignoring hidden directories.

## Risks
Regex parsing can miss multi-line or macro-generated forms not matching the expected flattened patterns. `parse_compatibles()` removes newlines before matching, which helps simple multiline declarations but can also hide syntax boundaries. Hidden directory filtering mutates `dirs` while iterating, which can skip adjacent hidden entries.

## Test/Build Signals
Signals are expected compatible strings on stdout, optional `filename: compatible(s): ...` records, and reduced output in driver-match mode. Tests should include OF declare macros, CPU_METHOD exclusions, `of_match_ptr()`, helper-call patterns, directories, and ignored hidden directories.
