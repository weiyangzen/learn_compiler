# Research: sources/llvm-project/clang/test/CodeGenCXX/fixed-point-mangle.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/fixed-point-mangle.cpp`

- Purpose: checks Itanium mangling for fixed-point `_Accum` and `_Fract` types, including signed/unsigned and `_Sat` variants.
- Important symbols/config: overload families `func` and `func2` covering primary and aliased spellings.
- Dependencies/integration: purely mangling/symbol-generation coverage for fixed-point extensions.
- Risks/study notes: no behavioral codegen here; this is a naming-ABI test. Aliased spellings are expected to mangle identically to canonical type forms.
