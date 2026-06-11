# Research: sources/llvm-project/clang/test/CodeGenCXX/dllimport-missing-key.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-missing-key.cpp`
Purpose: GNU/Cygwin regression for imported abstract bases without a key function. `QObjectData` is `dllimport`, has a pure virtual destructor and non-virtual method use through `LocalClass`, and the test expects imported vtable emission plus local RTTI/type-name support.

Important symbols are `QObjectData`, `LocalClass`, and `call()`. Dependencies are Itanium-style RTTI/vtable emission on Windows GNU targets. Integration role: complements the export-side missing-key test by ensuring imported metadata gets `available_externally dllimport` rather than being fully emitted. Risk/study note: the interesting behavior is metadata linkage, not the member call itself.
