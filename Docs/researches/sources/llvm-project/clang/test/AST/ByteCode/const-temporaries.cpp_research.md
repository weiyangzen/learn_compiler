# Research: sources/llvm-project/clang/test/AST/ByteCode/const-temporaries.cpp

Source group: `group-005011-5e3a9dc05bfb`
Grouped report: `Docs/researches/groups/group-005011-5e3a9dc05bfb_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/const-temporaries.cpp`
- Purpose: codegen regression for constant-emitted temporaries, destructor registration, reference-bound temporaries, and variable-template storage.
- Important symbols/configuration: `B b` with subobject mutations in constexpr ctor, `ModifyStaticTemporary::A` cases (`a`, `b`, `c`) showing full vs partial constant emission, variable templates binding references and packs, plus `Z`/`Z2` examples mutating static temporaries during initialization.
- Dependencies/integration: Darwin x86_64 `-emit-llvm` with C++14 and new interpreter only; `FileCheck` verifies globals like `_ZGR...` temporary backing storage and `__cxa_atexit`.
- Risks/study notes: focuses on how partially evaluated initializers are serialized to IR, especially when references name temporaries whose values are later mutated.
