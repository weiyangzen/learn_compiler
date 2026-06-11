# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512ni-builtins.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512ni-builtins.c`
- Purpose: lowering test for AVX10.2 neural/network-style instructions: FP16 dot-product, MPSADBW, VNNI INT8, and VNNI INT16 families.
- Configuration: x86_64 and i686, LLVM IR checks.
- Important symbols: `_mm512_dpph_ps`, `_mm512_mpsadbw_epu8`, `vpdpb*` INT8 dot-product accumulators, and `vpdpw*` INT16 dot-product accumulators, each with masked and maskz forms.
- Dependencies: `<immintrin.h>`, AVX10 target intrinsics such as `llvm.x86.avx10.vdpphps.512`, `vmpsadbw.512`, `vpdpbssd.512`, `vpdpwsud.512`.
- Integration role: verifies that Clang maps newer AVX10.2 high-throughput ML/data-processing intrinsics onto the correct backend intrinsics with proper mask lowering via `select`.
- Risks/study notes: the naming matrix is dense; studying signed/unsigned letter patterns (`bssd`, `bsud`, `buud`, `wusd`, etc.) is important because each maps to a distinct intrinsic.
