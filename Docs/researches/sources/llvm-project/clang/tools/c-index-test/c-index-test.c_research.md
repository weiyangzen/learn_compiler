# Research: sources/llvm-project/clang/tools/c-index-test/c-index-test.c

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/tools/c-index-test/c-index-test.c`
- Purpose: large libclang C-API test harness covering translation-unit loading, reparsing, diagnostics, cursor/type inspection, indexing, completion, token annotation, USRs, PCH, symbol graphs, and more.
- Important symbols/configuration: dispatch is centered in `cindextest_main`; major helpers include `createIndexWithInvocationEmissionPath`, `getDefaultParsingOptions`, `parse_remapped_files*`, `perform_test_load*`, `perform_code_completion`, `inspect_cursor_at`, `index_file/index_tu/index_compile_db`, `perform_token_annotation`, `write_pch_file`, `read_diagnostics`, and symbol-graph/USR utilities.
- Dependencies/integration: depends heavily on libclang headers/APIs, optional `libxml2` for comment XML validation, platform-specific path helpers (`basename`/`dirname` on Windows), and `core_main.cpp` for the `"core"` subcommand and shell execution hook.
- ABI/binary-tooling relevance: many commands explicitly probe manglings, linkage, visibility, bitwidth, type sizes/offsets, target info, PCH serialization, compilation databases, imported ASTs, symbol graph extraction, and indexing callbacks.
- Configuration surface: behavior is extensively controlled by environment variables such as `CINDEXTEST_EDITING`, `CINDEXTEST_FAILONERROR`, `CINDEXTEST_*PRINTINGPOLICY_*`, completion toggles, indexing toggles, execution/reparse controls, and invocation-emission path.
- Risks: this file is intentionally monolithic and C-style; memory management is manual, many code paths return early, and several fixed-size buffers/arrays (`arg_indices[20]`, `MAX_IMPORTED_ASTFILES`, command arg caps) impose hard limits. It also uses thread-based execution by default, which can hide ordering or flushing issues.
- Study notes: treat it as a catalog of libclang API usage patterns. The command-line usage text near the bottom is a good map of feature areas; the visitor callbacks (`PrintType`, `PrintManglings`, indexing callbacks) are the highest-value sections for API-surface understanding.
