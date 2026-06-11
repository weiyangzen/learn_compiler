# Research: sources/llvm-project/clang/test/Driver/fsanitize-cfi.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-cfi.c`
Major CFI/KCFI driver test covering required `-flto` and visibility conditions, sanitizer expansion sets, target support, cross-DSO mode, canonical jump tables, pointer generalization, stats, and incompatibilities such as `kcfi` with `cfi` or `cfi-mfcall` with cross-DSO. It is highly integration-heavy because it touches frontend flags, LTO mode, platform gating, and runtime/trap behavior.
