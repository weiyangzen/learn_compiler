# Research: sources/llvm-project/clang/test/CIR/CodeGen/vtable-emission.cpp

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vtable-emission.cpp`
Purpose: checks that defining a key function causes CIR to emit the class vtable, even with `-fno-rtti`.

Important symbols/configuration: `struct S { virtual void key(); virtual void nonKey() {} };`, out-of-line `S::key()`, and the emitted `_ZTV1S`. CIR expects a `#cir.vtable` constant with two null slots followed by `key` and `nonKey`; OGCG/LLVM check corresponding global constant layout.

Dependencies/integration role: this is a focused vtable-emission/linkage test. It also verifies that a vtable reference causes emission of the inline virtual `nonKey` body (`linkonce_odr` in CIR).

Risks: the test is explicitly staged around `-fno-rtti` to avoid unimplemented RTTI handling, so it will need revision once RTTI support lands. Even spelling changes to vtable record types or linkage attributes will affect the check shape.

Study notes: the file is small but important: it isolates “key function defined in this TU” from other C++ ABI concerns. The two leading null entries are part of the Itanium layout being modeled here in the no-RTTI configuration.
