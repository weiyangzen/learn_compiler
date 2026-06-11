# Research: sources/llvm-project/clang/test/Driver/print-runtime-dir.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-runtime-dir.c`
Purpose: checks `-print-runtime-dir` for a per-target resource layout. Important configuration is `--target=x86_64-pc-windows-msvc` with a resource dir containing target subdirectories; expected output is `<resource>/lib/<triple>`. Integration role: protects runtime library search-root computation. Risk/study note: this assumes per-target layout semantics rather than plain shared-lib layout.
