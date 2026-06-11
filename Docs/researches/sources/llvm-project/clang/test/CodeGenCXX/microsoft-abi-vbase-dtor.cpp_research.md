# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vbase-dtor.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vbase-dtor.cpp`
Purpose: regression for complete-destructor emission pulling in a needed defaulted virtual-base destructor on x64 MSVC ABI. Important symbols are `HasDtor`, `DefaultedDtor`, `HasCompleteDtor`, `useCompleteDtor`, and checks for `??_DHasCompleteDtor@@...` calling both `~HasCompleteDtor` and `~DefaultedDtor`, with `~DefaultedDtor` calling `~HasDtor`. Integration role: protects destructor dependency emission rather than pure IR shape; risk is “defaulted but never emitted” for subobject dtors reachable only through vbase-complete teardown, and study should follow the call chain from `delete p` to complete dtor to defaulted member dtor.
