# Research: sources/llvm-project/clang/test/CodeGenCXX/amdgcn-automatic-variable.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/amdgcn-automatic-variable.cpp`
- Purpose: Verifies AMDGCN automatic storage is placed in private address space `addrspace(5)` and bridged to generic pointers with `addrspacecast`.
- Key points: `func1` through `func7` cover locals, arrays, references passed to functions, class RAII with destructor calls, dead code after `return`, and `goto` into a scope; `explicit_private_address_space_ptr` checks explicit `opencl_private` pointer storage/loading. Risks/study notes: the test makes the private/generic pointer boundary explicit in IR and is useful for understanding AMDGPU stack lowering.
