# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetObjectFile.cpp

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetObjectFile.cpp`
Purpose: Hexagon ELF object-file lowering with custom small-data placement, explicit-section handling, jump-table/lookup-table placement, and section-suffix sorting by smallest addressable element size. Important configuration is `hexagon-small-data-threshold`, `mno-sort-sda`, `hexagon-statics-in-small-data`, `trace-gv-placement`, `hexagon-emit-jt-text`, and `hexagon-emit-lut-text`.

Dependencies/integration: extends `TargetLoweringObjectFileELF`, creates `.sdata`/`.sbss`, consults `TargetMachine` PIC/data-section flags, and is queried by `HexagonSplitConst32AndConst64` and target-machine setup. Risks/study notes: small-data eligibility excludes constants, arrays, opaque structs, and over-threshold sizes unless an explicit small-data section is already present; section sorting relies on declaration type shape rather than real access patterns, and lookup tables only move into text when they are used by exactly one function.
