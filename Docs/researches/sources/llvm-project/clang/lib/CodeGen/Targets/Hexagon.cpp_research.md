# Research: sources/llvm-project/clang/lib/CodeGen/Targets/Hexagon.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/Hexagon.cpp`
- Purpose: Hexagon ABI lowering, HVX-aware returns, and target-specific `va_arg` implementations for normal vs musl-like Linux layouts.
- Important symbols: `HexagonAdjustRegsLeft`, `classifyArgumentType`, `classifyReturnType`, `EmitVAArgForHexagon`, `EmitVAArgForHexagonLinux`, `EmitVAArgFromMemory`. Six argument registers are tracked.
- Dependencies/integration: uses target feature checks (`hvx`, `hvx-length64b/128b`), C++ record ABI rules, DWARF stack pointer register 29, and two different `va_list` structure interpretations selected by triple `isMusl()`.
- Risks/study notes: register accounting for >32-bit values is alignment-sensitive; `r5` can be consumed without carrying the value in regs. Linux varargs path is much more complex and mixes saved-reg-area vs overflow-area pointers, so ABI drift there is high-risk.
