# Research: sources/llvm-project/llvm/include/llvm/IR/SystemLibraries.h

Source group: `group-006218-9e1e3dc24a2a`
Grouped report: `Docs/researches/groups/group-006218-9e1e3dc24a2a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/SystemLibraries.h`
- Small enum-only header defining `VectorLibrary`, LLVM’s list of recognized vector math libraries: `Accelerate`, `DarwinLibSystemM`, `LIBMVEC`, `MASSV`, `SVML`, `SLEEFGNUABI`, `ArmPL`, `AMDLIBM`, plus `NoLibrary`.
- Integration role is configuration and dispatch for vectorizable-function population elsewhere in LLVM. Risk is low; the main study point is that this is only the selector enum, while actual symbol mappings live in `RuntimeLibcalls.td`.
