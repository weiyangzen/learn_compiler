# Research: sources/llvm-project/clang/test/CodeGenCXX/atomic-dllexport.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/atomic-dllexport.cpp`
- Purpose: Windows/MSVC ABI test ensuring synthesized special members of `dllexport` classes with atomic fields are themselves exported.
- Key points: `SomeStruct` contains `_Atomic(int) mData`; the implicitly generated copy assignment operator must be emitted with `dllexport`, and calling convention differs between 32-bit and 64-bit. Study note: this is a good example of attribute propagation to synthesized members.
