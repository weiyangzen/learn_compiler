# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-deviceptr.cpp

Source group: `group-005081-a5c6a77d689e`
Grouped report: `Docs/researches/groups/group-005081-a5c6a77d689e_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-deviceptr.cpp`
- Purpose: verifies `#pragma acc declare deviceptr(...)` lowering for pointer variables in member functions and free functions.
- Important symbols/configuration: pointer-only API (`HasSideEffects *ArgHSE`, `int *ArgInt`, `LocalHSE`, `LocalInt`) and emitted ops `acc.deviceptr`, `acc.declare_enter`, `acc.declare_exit`.
- Lowering model: each declared pointer variable becomes an `acc.deviceptr varPtr(...)` operand; unlike copy/create clauses, teardown only needs `acc.declare_exit token(...)` and no `copyout`, `delete`, or detach op.
- Integration role: ensures device-pointer association participates in the same declaration lifetime scaffolding as other declare clauses, including nested declarations in out-of-line member/free-function scopes and correct cleanup placement around `do_thing()`.
- Dependencies: CIR pointer allocas and stores plus ACC declaration ops; no bounds objects are needed because these are plain pointers, not sections.
- Risks/study notes: this is a narrowly scoped structural test; the main thing to study is that `deviceptr` affects mapping metadata only, so emitted teardown is minimal compared with `copy*`/`create` families.
