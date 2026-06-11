# Research: sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-always-null.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-always-null.cpp`

- Purpose: verifies compile-time elimination of impossible `dynamic_cast`s to null or `__cxa_bad_cast`, while retaining real runtime calls when castability is not statically decidable.
- Important symbols/config: `A`, `B final : A`, unrelated polymorphic `C`; pointer and reference casts in `nonnull1`, `nonnull2`, `f`, `g`, plus `dynamic_cast<void*>` null cases.
- Dependencies/integration: tests front-end exact-type reasoning feeding CodeGen simplification of RTTI calls.
- Risks/study notes: “polymorphic but unrelated” and “final-derived impossible downcast” are distinct cases. Pointer results become `null`; reference results call `__cxa_bad_cast` and end in unreachable code.
