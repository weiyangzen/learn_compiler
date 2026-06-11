# Research: sources/llvm-project/clang/test/CIR/CodeGen/static-local-in-ctor.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/static-local-in-ctor.cpp`
Purpose: verifies static locals declared inside constructor and destructor bodies are emitted with the expected mangled names and referenced from the base-subobject bodies. Important symbols are `_ZZN4CtorC1EvE1x`, `_ZZN4DtorD1EvE1y`, and the corresponding `cir.get_global` inside `CtorC2` and `DtorD2`. Integration role: this is a name-generation and emission-placement test for class special members under Itanium ABI conventions. Risks/study notes: constructor/destructor variant naming is easy to mismatch; the test ensures both ABI entry points refer to the same static.
