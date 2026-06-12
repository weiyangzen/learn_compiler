# Research: sources/linux/scripts/macro_checker.py

## Purpose
`macro_checker.py` scans C and header files for function-like macros whose formal parameters are not used in the replacement body.

## Important APIs/Data Structures
The command-line API accepts a file or directory path and `--verbose` to include conditional macro regions. Key globals are `macro_pattern`, false-positive regexes, `correct_macros`, and conditional compilation counters.

## Control Flow
`main()` decides file versus directory mode. Each file pass first records macros that look valid, then reports invalid ones. `file_check_macro()` handles multiline backslash macros, strips comments, skips non-C/non-header files, and optionally filters macros inside preprocessor conditionals.

## Dependencies
It uses only Python standard modules: `argparse`, `os`, and `re`.

## Integration Points
The tool can be run manually or from lint-style checks over kernel source directories. It expects normal preprocessor syntax and local filesystem traversal.

## Risks
Detection is regex-based and can mis-handle complex comments, stringized identifiers, token pasting, nested parentheses, or intentional unused parameters. The global `correct_macros` suppresses reports by macro name, which may hide unrelated bad definitions.

## Test/Build Signals
The only output signal is printed warnings like `Argument X is not used...`; silence means no matches under the script's heuristic, not formal preprocessor proof.
