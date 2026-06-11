# Research: sources/llvm-project/clang/test/Driver/mlong-double-128.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/mlong-double-128.c`
- Purpose: verifies forwarding and validation of `-mlong-double-128`.
- Important symbols/configuration: accepted on several PowerPC, x86, and musl/freebsd targets; last-option-wins behavior is checked with `-mlong-double-80`/`-128`; rejected on `aarch64`.
- Dependencies/integration: pure driver option parsing; no source semantics beyond `-###` output and diagnostics.
- Risks/study notes: useful for understanding target-gated FP ABI flags and precedence rules between conflicting long-double-width options.
