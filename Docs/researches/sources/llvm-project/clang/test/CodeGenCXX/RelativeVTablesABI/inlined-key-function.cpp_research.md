# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/inlined-key-function.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/inlined-key-function.cpp`
Purpose: validates the opposite case, where the key function itself is inline-defined. That makes `_ZTV1A.local`, RTTI, type name, and proxy `linkonce_odr`/COMDAT so any TU with the inline definition may emit them. Integration role is ensuring ODR-friendly emission under the relative ABI; risk is duplicate or missing vtables due to wrong key-function classification.
