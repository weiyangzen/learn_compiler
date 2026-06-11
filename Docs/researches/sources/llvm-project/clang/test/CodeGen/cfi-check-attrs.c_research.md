# Research: sources/llvm-project/clang/test/CodeGen/cfi-check-attrs.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-check-attrs.c`
- Purpose: tests attributes on the generated cross-DSO CFI entrypoint `__cfi_check`.
- Important symbols/configuration: target is `arm-unknown-linux` with `-funwind-tables=1 -fsanitize-cfi-cross-dso`.
- Dependencies/integration: verifies that generated `__cfi_check` is `weak` and gets `uwtable(sync)` in its attribute set, connecting unwind-table settings to sanitizer helper emission.
- Risks/study notes: narrow regression test; attribute propagation on synthesized functions is the only subject.
