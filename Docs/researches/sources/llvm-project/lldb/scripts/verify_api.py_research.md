# Research: sources/llvm-project/lldb/scripts/verify_api.py

## Purpose
This script verifies that one or more libraries export the undefined API symbols required by one or more executables. It is aimed at Darwin-style symbol inspection using `dsymutil`.

## Important APIs/data structures
`extract_exe_symbol_names(arch, exe_path, match_str)` shells out to `dsymutil --arch ... -s`, filters lines with `grep`, trims columns with `colrm`, and returns symbol names. `verify_api(all_args)` parses command-line options, collects exported library symbols, then checks executable undefined symbols against that set.

## Control flow
The script requires one or more `--arch` values and `--library` paths. It extracts `(SECT EXT)` symbols from each library for each arch, optionally prints them, compiles an optional API regex filter, then scans each executable's `(UNDF EXT)` symbols. Matching undefined symbols must appear in the library export list; missing symbols are reported per executable, otherwise `success` is printed.

## Dependencies
It uses standard `subprocess`, `optparse`, `os`, `os.path`, `re`, and `sys`. Runtime dependencies include `dsymutil`, `grep`, and `colrm`, making it Unix/Darwin oriented.

## Integration points
The script supports API compatibility checks for `LLDB.framework` or `liblldb` consumers. It can be run manually or from packaging/validation workflows to detect missing exported APIs.

## Risks
The symbol extraction pipeline is shell-string based and sensitive to tool output columns. The script prints missing-symbol errors but does not aggregate a final nonzero exit for missing executable symbols in the shown flow. Library options are not explicitly checked for absence before iteration.

## Test/build signals
Success is `success` for each executable/architecture pair. Failures print `missing symbol` lines or command errors from `dsymutil`. A robust validation should include an executable fixture with known defined and undefined symbols.
