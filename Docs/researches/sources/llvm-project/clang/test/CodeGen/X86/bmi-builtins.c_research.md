# Research: sources/llvm-project/clang/test/CodeGen/X86/bmi-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/bmi-builtins.c`
Purpose: broad BMI1 lowering/constexpr coverage across AMD-style `__foo` and Intel-style `_foo` interfaces, plus TZCNT compatibility paths.  
Key symbols/config: tests `_tzcnt`, `andn`, `bextr`, `blsi`, `blsmsk`, `blsr` for 16/32/64-bit forms; `TEST_TZCNT` gates a Windows/MSVC path where only TZCNT checks run; many `static_assert` arrays validate constant folding.  
Dependencies/integration: `<immintrin.h>`; IR uses generic arithmetic/bitwise ops for some intrinsics and target intrinsics `llvm.x86.bmi.bextr.{32,64}` for extract.  
Risks/study notes: important nuance is that Intel `_bextr_u32/u64` packs start/len from separate immediates, while AMD-style `__bextr_*` takes a combined control operand; tests also encode TZCNT’s zero-input result width behavior.
