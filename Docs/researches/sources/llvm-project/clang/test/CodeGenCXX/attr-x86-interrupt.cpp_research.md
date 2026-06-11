# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-x86-interrupt.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-x86-interrupt.cpp`
- Purpose: verifies x86/x86_64 `interrupt` attribute lowers to `x86_intrcc` and keeps functions in the used lists across Linux and Windows ABIs.
- Important symbols/config: free `foo7`, namespaced `S::foo8`, and static member `St::foo9`; parameter `uword` tracks 32-bit vs 64-bit second-parameter width. Linux uses `@llvm.compiler.used`, Windows uses `@llvm.used`.
- Dependencies/integration: target-specific calling convention lowering, byval treatment of the interrupt frame argument, and ABI-dependent used-list choice.
- Risks: exact signature details are target- and ABI-sensitive. Good study file for emitted calling convention plus symbol-retention behavior.
