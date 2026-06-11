# Research: sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-array-addrspace.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-array-addrspace.cpp`
- Purpose: tests that AMDGPU address spaces survive array decay and element access.
- Key symbols: `globalArr[10]`, `takes_ptr`, `pass_global_array()`, `index_global_array(int)`.
- Configuration: compares CIR, CIR-to-LLVM, and classic LLVM for array-to-pointer decay and element GEP/load patterns on address-space-1 globals.
- Integration role: covers two critical CIR ops, `array_to_ptrdecay` and `get_element`, and the needed `address_space` cast to flat pointers for calls.
- Risks/study notes: incorrect preservation would either emit flat pointers too early or lose AS on loads; classic codegen differs slightly for indexing by addrspacecasting the base first, so CIR is asserting a more AS-preserving path.
