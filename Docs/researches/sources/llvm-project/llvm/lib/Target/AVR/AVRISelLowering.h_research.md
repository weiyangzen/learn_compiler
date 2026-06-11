# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRISelLowering.h

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRISelLowering.h`
- Purpose: declaration surface for AVR DAG lowering and backend-specific lowering hooks.
- Important symbols: `AVRTargetLowering` overrides core LLVM hooks for operation lowering, illegal type replacement, addressing modes, calling convention lowering, custom inserters, inline asm constraints, and named-register lookup.
- Configuration choices exposed here: shift amounts are always `i8`, compare libcalls return `i8`, arguments are not split little-endian, and `preferredShiftLegalizationStrategy` forces wider shifts toward libcalls unless custom lowering intervenes.
- Integration role: this header is the contract between generic SelectionDAG infrastructure and AVR-specific lowering in `AVRISelLowering.cpp`; it also exposes helper entry points such as `insertShift`, `insertWideShift`, and `insertAtomicArithmeticOp` used during pseudo expansion.
- Dependencies: inherits from `TargetLowering`, stores a reference to `AVRSubtarget`, and relies on generated `AVRISD` node enums via other included headers.
- Risks/study notes: the header is compact, but it reveals backend policy decisions that matter later: custom compare lowering, custom shifts, no tail calls, and explicit inline asm/register-name support. Use it as a map before reading the `.cpp`.
