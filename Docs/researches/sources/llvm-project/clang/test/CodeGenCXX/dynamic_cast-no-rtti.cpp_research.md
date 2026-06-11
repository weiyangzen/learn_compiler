# Research: sources/llvm-project/clang/test/CodeGenCXX/dynamic_cast-no-rtti.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic_cast-no-rtti.cpp`

- Purpose: proves some `dynamic_cast`s remain legal under `-fno-rtti` when they can be resolved statically without RTTI runtime support.
- Important symbols/config: upcast `B* -> A*` and no-op `B* -> B*`.
- Dependencies/integration: tests the front end’s distinction between syntax requiring RTTI in general and specific casts reducible to simple pointer conversions.
- Risks/study notes: this is intentionally narrow; anything needing runtime class checks would be invalid or require RTTI. The absence of `__dynamic_cast` is the core result.
