# Research: sources/llvm-project/clang/test/CIR/CodeGen/launder.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/launder.cpp`
- Purpose: verifies `__builtin_launder` lowering with and without `-fstrict-vtable-pointers`.
- Important symbols/configuration: `Base`, `Derived`, `VirtMem`, `use_derived`, `use_vm`; strict mode expects `cir.launder` / `llvm.launder.invariant.group.p0`, non-strict mode collapses to identity.
- Dependencies/integration: ties CIR builtin lowering to an LLVM invariant-group intrinsic only when the frontend flag enables the optimization contract.
- Risks/study notes: correctness here is flag-gated semantics; emitting launder unconditionally would be wrong, but skipping it under strict-vtable mode would lose aliasing/vptr guarantees.
