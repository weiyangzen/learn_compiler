# Research: sources/llvm-project/libcxx/utils/libcxx/sym_check/extract.py

## Purpose
This module extracts normalized ABI symbol dictionaries from static or shared libraries using platform tools.

## Important APIs and Data Structures
`NMExtractor`, `ReadElfExtractor`, and `AIXDumpExtractor` are extractor classes with `find_tool()` and `extract()` methods. Extracted symbols are dictionaries with `name`, `type`, `is_defined`, and sometimes `size`, `storage_mapping_class`, or `import_export`. Top-level helpers are `is_static_library()` and `extract_symbols()`.

## Control Flow
`extract_symbols()` determines static-library status if needed, then selects `AIXDumpExtractor` on AIX, `ReadElfExtractor` for non-static ELF when available, or `NMExtractor` otherwise. Each extractor runs the external tool, parses rows, drops ignored names such as `_init` and `_fini`, filters unwanted local/internal symbols, and returns normalized dictionaries.

`NMExtractor` uses `nm -P -g`, maps common one-letter symbol types to `FUNC` or `OBJECT`, strips duplicate version markers, serializes/deduplicates through `repr`, then reloads with `util.read_syms_from_list()`. `ReadElfExtractor` parses `.dynsym`; `AIXDumpExtractor` parses loader symbol table lines and detects shared objects via `dump -ov`.

## Dependencies
It imports `os.path`, `os.environ`, `re`, `shutil`, `subprocess`, `sys`, and `libcxx.sym_check.util`. It depends on external tools `nm`, `readelf`, or AIX `dump`.

## Integration Points
The output feeds `sym_check.diff`, `sym_check.util.write_syms()`, and ABI comparison scripts. Platform-specific extraction allows the same ABI checker to run on ELF, Mach-O via `nm`, and AIX XCOFF.

## Risks
Parsing is tightly coupled to external tool output formats. `ReadElfExtractor` asserts no static libraries and has fixed column expectations. AIX static archives are not supported by `dump`. Tool absence exits the process. Filtering choices can hide symbols if type mappings or ignore lists are wrong.

## Test/Build Signals
Signals include successful extraction from known shared/static libraries on each platform, stable serialized symbol lists, and ABI diff tests that do not report spurious churn after tool upgrades.
