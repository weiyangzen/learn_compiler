# Research: sources/llvm-project/clang/lib/CodeGen/Targets/AVR.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/AVR.cpp`
- Purpose: implements AVR/AVRTiny calling convention using register budgets for params and returns, plus AVR-specific global-address-space diagnostics and interrupt/signal attrs.
- Important symbols: `AVRABIInfo(ParamRegs, RetRegs)`, `classifyReturnType`, `classifyArgumentType`, `computeInfo`. Large returns consume an implicit pointer; i8 returns stay i8 instead of widening.
- Dependencies/integration: tied to GCC AVR calling-convention docs, `DefaultABIInfo`, target AS checks via `isTargetAddressSpace`, and diagnostics `err_verify_nonconst_addrspace`. `AVRTargetCodeGenInfo::setTargetAttributes` emits `"interrupt"` and `"signal"`.
- Risks/study notes: once an argument does not fit remaining registers, all later args are treated as memory-passed but still marked `getDirect()` to preserve GCC-compatible frame layout; that is subtle and easy to break if “fixing” it to indirect passing.
