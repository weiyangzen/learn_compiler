# Research: sources/llvm-project/llvm/lib/CodeGenTypes/LowLevelType.cpp

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/CodeGenTypes/LowLevelType.cpp`
- Purpose: implements non-header-heavy `LLT` behavior, especially `LLT(MVT)` conversion and textual printing/dumping.
- Important symbols/config: static flag `LLT::ExtendedLLT`; helper `getFpSemanticsForMVT`; constructor branches between legacy compact behavior and richer typed behavior (`INTEGER`, `FLOAT`, `VECTOR_INTEGER`, `VECTOR_FLOAT`, etc.); `print()` encodes LLT text forms.
- Dependencies/integration: depends on `llvm/CodeGenTypes/LowLevelType.h`, `MVT`, `ElementCount`, and `raw_ostream`; this is foundational GlobalISel/codegen type plumbing.
- Risks/study notes: behavior materially changes with global `ExtendedLLT`; invalid/scalable-target-ext cases collapse to `Kind::INVALID`. The constructor intentionally treats aggregates like scalars for GlobalISel purposes.
