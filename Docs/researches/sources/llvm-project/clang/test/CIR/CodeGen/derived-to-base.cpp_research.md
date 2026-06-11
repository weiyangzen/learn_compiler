# Research: sources/llvm-project/clang/test/CIR/CodeGen/derived-to-base.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/derived-to-base.cpp`
Basic derived-to-base address adjustments for calls, parameter passing, returns, and volatile member access. `cir.base_class_addr` is the core symbol throughout, and the file’s role is to prove CIR can form base subobject pointers consistently; note the inline TODO that constructors are only present because base zero-init is still missing.
