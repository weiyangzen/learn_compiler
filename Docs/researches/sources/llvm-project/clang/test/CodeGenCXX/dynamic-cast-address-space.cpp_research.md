# Research: sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-address-space.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-address-space.cpp`

- Purpose: validates `dynamic_cast` lowering on GPU/SPIR-V-style targets where objects, vtables, RTTI, and EH runtime values live in non-default address spaces.
- Important symbols/config: polymorphic `A`/`B`, global `B fail`, function `const B& f(A *a)` with `try`/`catch`; checks both AMDGCN and SPIR-V (`WITH-NONZERO-DEFAULT-AS`).
- Dependencies/integration: covers address-space-qualified RTTI/vtable globals, `addrspacecast`, EH personality/runtime calls, and `__dynamic_cast` signatures.
- Risks/study notes: address-space mismatches are the main hazard; the test documents exact places where Clang must preserve addrspace(1)/addrspace(4) instead of default pointers.
