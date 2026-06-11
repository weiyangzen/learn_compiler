# Research: sources/llvm-project/clang/lib/Headers/avxvnniint8intrin.h

Source group: `group-004931-e2aeb08934c0`
Grouped report: `Docs/researches/groups/group-004931-e2aeb08934c0_research.md`

## `sources/llvm-project/clang/lib/Headers/avxvnniint8intrin.h`

- Purpose: defines AVX VNNI INT8 dot-product intrinsics that multiply groups of 4 adjacent 8-bit pairs, sum them, and accumulate into 32-bit destination lanes.
- Important symbols/configuration: macro-only API surface for 128-bit and 256-bit forms of `_dpbssd`, `_dpbssds`, `_dpbsud`, `_dpbsuds`, `_dpbuud`, and `_dpbuuds`. These cover signed/signed, signed/unsigned, and unsigned/unsigned byte products plus saturating variants.
- Dependencies: same inclusion model as the INT16 header; uses `__m128i`/`__m256i` and vector builtin types like `__v16qi`, `__v32qi`, `__v16qu`, `__v32qu`, with direct lowering to `__builtin_ia32_vpdp*` builtins.
- Integration role: this is the front-end intrinsic layer for INT8 VNNI accumulation, the common shape used in low-precision GEMM / inference kernels. The header is purely declarative: names, operand signedness, and builtin mapping.
- Risks and study notes: the operand signedness matrix is easy to mix up, especially between `bssd`, `bsud`, and `buud`; saturating forms change accumulation semantics materially. Documentation quality is slightly rougher than the core AVX header: large `clang-format off` blocks, and the `_mm256_dpbuuds_epi32` comment starts mid-sentence, so again the macro definitions are the authoritative part. This file pairs well with the INT16 header for studying LLVM’s naming scheme across VNNI families.
