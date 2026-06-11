# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlbw-builtins.c

Source group: `group-005066-cc595568ff22`
Grouped report: `Docs/researches/groups/group-005066-cc595568ff22_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlbw-builtins.c`
Purpose: covers VL+BW mask-to-vector moves and sign-mask extraction for 8-bit and 16-bit lanes under 128/256/512-bit widths.

Important symbols/configuration: tests run under both `+avx512bw +avx512vl` and `+avx10.1-512 +avx512vl`; OGCG additionally covers Darwin with both AVX512BW and AVX10.1-512 combinations. Core patterns are mask scalar bitcast to `<N x i1>`, sign-extension to integer lanes for `movm`, and signed-less-than-zero compares for `movepi*_mask`.

Dependencies/integration role: depends on `<immintrin.h>` only. It extends the common mask-lowering scheme to narrower element sizes and confirms that AVX10.1-512 does not alter expected CIR/LLVM behavior for these builtins.

Risks: dual-feature coverage means target gating changes could alter which header implementation is selected; tests are exact about lane counts and sign-extension width, so any ABI reshaping in headers will ripple through.

Study notes: this is the small-lane analogue of the DQ/VLDQ movm/movepi-mask files. Comparing them is useful for seeing that the frontend consistently models “mask to vector integer” as sign-extension from `<N x i1>` regardless of destination lane width.
