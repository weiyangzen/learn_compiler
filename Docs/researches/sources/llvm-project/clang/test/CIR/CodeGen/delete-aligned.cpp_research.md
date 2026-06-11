# Research: sources/llvm-project/clang/test/CIR/CodeGen/delete-aligned.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/delete-aligned.cpp`
Checks that `delete p` selects aligned deallocation for over-aligned C++17 types, either global (`_ZdlPvmSt11align_val_t`) or class-specific (`B::operator delete(void*, align_val_t)`). Important constants are object size `512` and alignment `32`; the main risk is ABI-dependent size/alignment selection and overload resolution among distracting delete forms.
