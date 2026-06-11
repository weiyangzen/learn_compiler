# Research: sources/llvm-project/llvm/lib/CodeGen/FaultMaps.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/FaultMaps.cpp`
- Purpose: records faulting operations and serializes per-function fault map metadata into a dedicated object-file section.
- Important symbols/config: `FaultMaps::recordFaultingOp()` stores function-relative faulting/handler offsets; `serializeToFaultMapSection()` writes section header and per-function tables; version constant is `1`.
- Dependencies: tightly coupled to `AsmPrinter`, `MCStreamer`, `MCContext`, `MCObjectFileInfo`, and MC expression construction using symbol subtraction.
- Integration role: backend emission helper used during assembly printing, not a standard IR/MIR pass.
- Risks: section format is ABI-like and versioned; offsets are relative to `CurrentFnSymForSize`, so symbol management must stay consistent with consumers.
- Study notes: emitted layout is simple: global header, function count, then for each function an address, record count, reserved field, and `(kind, fault offset, handler offset)` tuples.
