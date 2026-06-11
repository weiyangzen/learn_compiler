# Research: sources/llvm-project/clang/test/CodeGen/arm-soft-float-abi-filtering.c

Source group: `group-005748-98278b39ece2`
Grouped report: `Docs/researches/groups/group-005748-98278b39ece2_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-soft-float-abi-filtering.c`
- Purpose: checks that `soft-float-abi` is filtered out of emitted target-feature strings and rejected in per-function `target(...)` attributes.
- Important symbols/configuration: compile once normally for IR inspection and once under `-verify`; functions are `foo`, `bar` with `target("crc")`, and `baz` with `target("soft-float-abi")`.
- Dependencies and integration role: `RUN` uses `-target-feature "+soft-float-abi"` on `arm-none-linux-gnueabi`; `CHECK-NOT: +soft-float-abi` asserts the feature does not appear in IR attributes; `baz` expects a warning that `soft-float-abi` is unsupported in a `target` attribute string.
- Risks: this is feature-sanitization logic, so regressions could surface as illegal per-function feature strings or backend-visible noise in attribute lists.
- Study notes: `bar` provides a control case showing that supported per-function features still work while the filtered feature is suppressed.
