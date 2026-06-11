# Research: sources/llvm-project/clang/test/SemaTemplate/defaulted-destructor-in-temporary.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/defaulted-destructor-in-temporary.cpp`
Purpose: IR-level regression that a defaulted destructor for a template-instantiated temporary gets emitted.

- Configuration: C++11, emits LLVM IR and checks for `Str::~Str()` symbol with `FileCheck`.
- Important symbols: `Str`, defaulted `~Str()`, template member `E::h`, `s = {};`.
- Dependencies: codegen for defaulted destructors during template instantiation and temporary assignment.
- Integration role: ensures template instantiation/codegen does not omit required destructor emission when a temporary `Str{}` is assigned.
- Risks: ABI/codegen oriented, not just Sema.
- Study notes: the key observable is emitted `linkonce_odr` destructor definition.
