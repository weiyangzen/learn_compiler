# Research: sources/llvm-project/llvm/lib/Support/ARMWinEH.cpp

Source group: `group-006380-356297037217`
Grouped report: `Docs/researches/groups/group-006380-356297037217_research.md`

## `sources/llvm-project/llvm/lib/Support/ARMWinEH.cpp`
- Purpose: computes saved-register masks for Windows-on-ARM unwind metadata.
- Important symbols: `ARM::WinEH::SavedRegisterMask(const RuntimeFunction &RF, bool Prologue)` builds a GPR mask and VFP mask from encoded `RuntimeFunction` fields such as `Reg()`, `R()`, `L()`, `C()`, `Ret()`, `H()`, and `StackAdjust()`, with special handling for prologue vs epilogue and folding helpers `PrologueFolding`/`EpilogueFolding`.
- Dependencies/configuration: depends on `ARMWinEH.h` for `RuntimeFunction`, `ReturnType`, and folding helpers.
- Integration role: part of unwind-info interpretation/emission for Windows ARM exception handling support.
- Risks: dense bit arithmetic and instruction-encoding-specific conventions make this easy to break. Behavior changes based on `Ret()`/`H()` combinations and folded stack adjustments are subtle.
- Study notes: read it alongside the `RuntimeFunction` bitfield definitions in the header; the masks make more sense once the packed unwind encoding is known.
