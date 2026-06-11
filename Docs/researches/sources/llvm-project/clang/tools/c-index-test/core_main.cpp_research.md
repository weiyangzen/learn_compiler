# Research: sources/llvm-project/clang/tools/c-index-test/core_main.cpp

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/tools/c-index-test/core_main.cpp`
- Purpose: C++ “core” mode for `c-index-test`, focused on Clang indexing internals rather than the plain libclang C API.
- Important symbols/configuration: `PrintIndexDataConsumer` implements `IndexDataConsumer`; `printSourceSymbols` builds a `CompilerInvocation` and runs an indexing action; `printSourceSymbolsFromModule` indexes an already-built module; `indextest_core_main` parses options; `indextest_perform_shell_execution` runs tokenized shell commands.
- Dependencies/integration: uses Clang frontend/index/serialization/USR infrastructure, LLVM command-line and execution helpers, and is invoked from `c-index-test.c` when argv[1] is `"core"`.
- ABI/binary-tooling relevance: can index imported modules, dump module inputs, and print symbol names plus USRs/codegen names, so it is directly useful for tooling and module-boundary research.
- Risks/study notes: option surface is intentionally narrow (`PrintSourceSymbols` only in this slice); module import dumping walks modules but explicitly skips recursive dependencies.
