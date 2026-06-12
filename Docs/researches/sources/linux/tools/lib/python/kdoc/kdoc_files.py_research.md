# Research: sources/linux/tools/lib/python/kdoc/kdoc_files.py

## Purpose

`kdoc_files.py` orchestrates kernel-doc parsing over one or more source files. It discovers C-like files, configures parser/output behavior, caches parsed documentation and export-symbol tables, and yields formatted output or YAML test data.

## Important APIs and Data Structures

Core classes are `GlobSourceFiles`, `KdocConfig`, and `KernelFiles`. Important methods include `GlobSourceFiles.parse_files()`, `KernelFiles.parse_file()`, `KernelFiles.process_export_file()`, `KernelFiles.parse()`, `KernelFiles.out_msg()`, and `KernelFiles.msg()`. State includes parsed `results`, `export_table`, `files`, `export_files`, `out_style`, optional `test_file`, and shared `config`.

## Control Flow

File discovery expands directories recursively for `.c` and `.h` files and invokes a not-found callback for missing paths. `KernelFiles` configures verbosity and warning policy from arguments and environment, creates output and transform helpers, parses requested files with `KernelDoc`, optionally parses export-only files, and later iterates parsed symbols through output filters. For YAML mode it sends symbols to `KDocTestFile`; otherwise it yields `(fname, msg)` pairs.

## Dependencies

The file depends on `logging`, `os`, `re`, `KernelDoc`, `CTransforms`, `OutputFormat`, and `KDocTestFile`.

## Integration Points

This is the high-level entry point tying parser, C transformations, output styles, export filters, environment variables, and optional YAML testing together. `kdoc_output.py` supplies output format classes used by `out_style`.

## Risks

Caching avoids duplicate parsing, so stale results can occur if a caller expects reparsing within one object. Export/internal filtering depends on complete export tables. Environment-derived `KCFLAGS` and `KDOC_WERROR` influence warning-as-error behavior.

## Test and Build Signals

Signals include recursive file expansion, warning on missing files, successful parser invocation, export-table population, filtered output for all/exported/internal/specific symbols, and YAML output being written when requested.
