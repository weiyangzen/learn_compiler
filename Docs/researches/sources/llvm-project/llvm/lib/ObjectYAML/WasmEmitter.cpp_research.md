# Research: sources/llvm-project/llvm/lib/ObjectYAML/WasmEmitter.cpp

Source group: `group-006372-c4fa48a38531`
Grouped report: `Docs/researches/groups/group-006372-c4fa48a38531_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/WasmEmitter.cpp`
- Purpose: WebAssembly emitter for `yaml2wasm`; writes module header, standard/custom sections, and synthetic relocation custom sections.
- Important symbols/configuration: `WasmWriter` owns counters for imported functions/globals/tables/tags and has per-section `writeSectionContent` overloads; `writeInitExpr` handles either structured simple init expressions or raw extended bodies; `SubSectionWriter` buffers custom subsection payloads so their ULEB sizes can be prefixed correctly.
- Dependencies/integration/risk notes: depends on `llvm/Object/Wasm.h`, LEB128 helpers, and `WasmSectionOrderChecker`; key risks are index-order validation (`ExpectedIndex` checks), limited opcode handling in non-extended init expressions, and section-size/header-size encoding constraints.
