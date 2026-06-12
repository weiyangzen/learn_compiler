# Research: sources/llvm-project/lldb/scripts/version-header-fix.py

## Purpose
This script generates a build-time version of `lldb-defines.h` by uncommenting and filling LLDB version macros from CMake-provided major, minor, and patch values.

## Important APIs/data structures
Regex constants match commented macro placeholders for `LLDB_VERSION`, `LLDB_REVISION`, and `LLDB_VERSION_STRING`. `main` parses input/output paths and version components, creates the output directory if needed, transforms the input buffer, and writes it.

## Control flow
The script reads the input header, replaces the commented `LLDB_VERSION` placeholder with the major number, `LLDB_REVISION` with the patch number, and `LLDB_VERSION_STRING` with `major.minor.patch`, then writes the output header.

## Dependencies
It uses standard `argparse`, `os`, and `re`. It assumes the input header contains exactly the commented macro placeholder forms matched by the regexes.

## Integration points
`source/API/CMakeLists.txt` invokes this script after header staging to generate `${build}/include/lldb/lldb-defines.h`, because the raw source header is skipped during initial staging.

## Risks
If the source header formatting changes, replacements may silently not happen. The script maps `LLDB_REVISION` to patch, which is correct for this flow but important to preserve consistently. Missing command-line version values would be stringified as `None`.

## Test/build signals
Build validation is a staged `lldb-defines.h` containing concrete version macros and successful compilation of public API users. Focused testing can compare an input header fixture to expected output for a version triple.
