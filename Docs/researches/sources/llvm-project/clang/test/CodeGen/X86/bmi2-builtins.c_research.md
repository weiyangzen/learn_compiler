# Research: sources/llvm-project/clang/test/CodeGen/X86/bmi2-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/bmi2-builtins.c`
Purpose: BMI2 CodeGen and constexpr coverage for zero-high bits, parallel deposit/extract, and MULX.  
Key symbols/config: wrappers for `_bzhi`, `_pdep`, `_pext`, `_mulx`; 32-bit `_mulx_u32` only on i386 and `_mulx_u64` only on x86_64; many compile-time assertions validate semantics.  
Dependencies/integration: `<immintrin.h>` only; checks target intrinsics `llvm.x86.bmi.{bzhi,pdep,pext}.{32,64}` and plain wide `mul` IR for MULX.  
Risks/study notes: MULX is modeled as ordinary widened multiply plus explicit high-part extraction, so backend legality matters later; constexpr cases also document masking of shift counts in `bzhi`.
