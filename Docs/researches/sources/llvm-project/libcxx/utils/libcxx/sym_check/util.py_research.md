# Research: sources/llvm-project/libcxx/utils/libcxx/sym_check/util.py

## Purpose
This module provides shared serialization, demangling, library detection, extraction dispatch, and libc++/C++ ABI symbol filtering helpers.

## Important APIs and Data Structures
Symbol lists are lists of Python dictionaries serialized one per line with `pformat()` and loaded with `ast.literal_eval()`. Important functions include `read_syms_from_list()`, `read_syms_from_file()`, `read_exclusions()`, `write_syms()`, `demangle_symbol()`, `is_library_file()`, `extract_or_load()`, `adjust_mangled_name()`, `is_stdlib_symbol_name()`, and `filter_stdlib_symbols()`.

Large static lists `new_delete_std_symbols` and `cxxabi_symbols` identify known standard-library and ABI support symbols.

## Control Flow
Read helpers parse symbol files or exclusion files. `write_syms()` sorts by `name`, optionally filters, optionally emits only names, and writes to stdout or a file. File-kind helpers inspect magic bytes for ELF, Mach-O, XCOFF, or AIX big archive format. `extract_or_load()` chooses live extraction for library files or text loading otherwise. `filter_stdlib_symbols()` canonicalizes mangled names and splits symbols into standard-library and other buckets.

## Dependencies
It imports `pprint.pformat`, `ast`, `re`, `shutil`, `subprocess`, and `sys`. It optionally uses external `c++filt` for demangling and imports `libcxx.sym_check.extract` lazily inside `extract_or_load()`.

## Integration Points
All symbol-check modules depend on this file for common symbol representation. ABI comparison scripts use it to load baselines, extract current symbols, write outputs, demangle reports, and separate libc++ symbols from foreign runtime symbols.

## Risks
`ast.literal_eval()` expects trusted symbol-list formatting produced by this tooling. Magic-byte detection can misclassify unusual archives. `demangle_symbol()` invokes `c++filt` once per symbol, which can be slow for large reports. The standard-library filter is heuristic and may need updates for new ABI symbol naming patterns.

## Test/Build Signals
Signals include round-tripping symbol lists through `write_syms()` and `read_syms_from_file()`, correct library-kind detection on platform fixtures, and stable `filter_stdlib_symbols()` splits for known libc++/cxxabi symbols.
