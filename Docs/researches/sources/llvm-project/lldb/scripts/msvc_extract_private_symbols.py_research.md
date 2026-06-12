# Research: sources/llvm-project/lldb/scripts/msvc_extract_private_symbols.py

## Purpose
This script generates an export-symbol list for MSVC builds of `liblldb` when private `lldb_private` symbols need to be exported from static libraries or object files.

## Important APIs/data structures
`extract_symbols(nm_path, lib)` runs `llvm-nm`, scans global text/data-like symbols with a regex for mangled names containing `lldb_private`, filters deleting destructors, and returns a set. `main` normalizes library arguments, aggregates symbols, and writes a sorted output file.

## Control flow
The script parses `-o`, `--nm`, and one or more library names. For each library argument, it resolves common suffixes `.lib`, `.a`, `.obj`, or `.o`, including optional `lib` prefix. It extracts symbols from each resolved file, deduplicates them, and writes one symbol per line.

## Dependencies
It uses standard `argparse`, `os`, `re`, `subprocess`, and `sys`. It depends on `llvm-nm` output format for MSVC-style mangled symbols and on the libraries existing in the working directory or as provided paths.

## Integration points
`source/API/CMakeLists.txt` invokes this script on Windows when `LLDB_EXPORT_ALL_SYMBOLS` is enabled, then feeds the generated symbol file to `add_llvm_symbol_exports(liblldb ...)`.

## Risks
The regex is tailored to mangled MSVC symbols containing `lldb_private` and may miss format changes or non-text symbol classes. The script does not inspect the `llvm-nm` process exit code after reading stdout. Exporting too many private symbols can hit DLL/export limits, so CMake filters plugin libraries before invoking it.

## Test/build signals
Build validation is generation of `liblldb_private.symbols` and successful linking of `liblldb` on Windows. Focused tests can run the regex over captured `llvm-nm` output and assert destructor filtering and sorting.
