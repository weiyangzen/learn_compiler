# Research: sources/llvm-project/llvm/lib/CodeGen/RegisterBank.cpp

Source group: `group-006300-4bfad6f00929`
Grouped report: `Docs/researches/groups/group-006300-4bfad6f00929_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegisterBank.cpp`
- Purpose: implementation of `RegisterBank` validation, equality, and debug printing for GlobalISel register-bank metadata.
- Important symbols: `verify`, `covers`, `operator==`, `dump`, and `print`.
- Dependencies: `RegisterBankInfo`, `TargetRegisterInfo`, debug support, and the bank’s internal `CoveredClasses` bitmap.
- Integration role: represents one target register bank and provides assertions/debug tooling to ensure bank coverage metadata is internally coherent.
- Risks: the subclass-verification loop appears suspicious: inside the `SubRCId` loop it fetches `TRI.getRegClass(RCId)` again instead of `SubRCId`, so the debug-only verification path may fail to actually inspect subclasses; `operator==` assumes singleton bank instances per compilation.
- Study notes: `covers` is a simple bitmap test, while `print(..., IsForDebug=true)` is the practical way to inspect bank/class coverage during GlobalISel debugging.
