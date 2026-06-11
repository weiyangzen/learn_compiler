# Research: sources/llvm-project/clang/tools/clang-scan-deps/Opts.td

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-scan-deps/Opts.td`
Purpose: TableGen definition for `clang-scan-deps` options. Important configuration: modes/formats, module-files dir, arg optimizations, compilation DB vs `--` command ingestion, module names/targets, resource-dir recipe, timing/visibility/async/round-trip controls, cache flushing, and verbatim-args. Dependencies: generates `Opts.inc` for parser tables in `ClangScanDeps.cpp`. Integration role: encodes the scanner’s user contract, especially around compile-command adjustment and output mode selection. Risks/study notes: `DASH_DASH` remaining-args handling is crucial for per-file mode.
