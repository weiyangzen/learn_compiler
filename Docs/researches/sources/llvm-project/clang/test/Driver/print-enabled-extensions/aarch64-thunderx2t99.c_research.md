# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderx2t99.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderx2t99.c`
Purpose: verifies `thunderx2t99` adds a small Armv8.1-era increment over `thunderx`. Key extra rows are `LOR`, `LSE`, `PAN`, `RDM`, and `VHE`, showing the driver’s step-up in CPU capability modeling. Integration role: confirms a specific vendor tuning name maps to the correct moderate feature bundle. Risk/study note: compact differential coverage makes it useful for spotting accidental regressions in v8.1 features.
