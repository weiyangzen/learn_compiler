# Research: sources/llvm-project/clang/lib/Headers/avx10_2satcvtintrin.h

Source group: `group-004924-88889dfc07d9`
Grouped report: `Docs/researches/groups/group-004924-88889dfc07d9_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2satcvtintrin.h`
Purpose: AVX10.2 saturating conversion intrinsics from BF16/FP16/FP32 to packed 8-bit signed/unsigned integers, with both rounding and truncating (`cvt` vs `cvtt`) families and mask/maskz variants.

Important symbols/configuration:
- Entire file is macro-based.
- Naming pattern:
  - `ipcvts` = rounded/saturating packed convert to integer.
  - `ipcvtts` = truncating/saturating packed convert to integer.
  - Suffixes distinguish source type and signedness, e.g. `bf16_epi8`, `ph_epu8`, `ps_epi8`.
- BF16 paths use dedicated BF16 builtins; FP16/FP32 paths use mask builtins returning packed byte results.

Dependencies/integration:
- Depends on BF16/FP16 vector typedefs (`__m128bh`, `__m256bh`, `__m128h`, `__m256h`) plus integer zero helpers from `<immintrin.h>`.
- Acts as the header-level exposure of AVX10.2 low-precision-to-int8 quantization-style operations.

Risks:
- Macro-only API has the usual debugging and type-diagnosis drawbacks.
- Mixed builtin styles are visible: BF16 conversions sometimes use separate `selectw_*` masking after an unmasked builtin, while FP16/FP32 conversions often use builtin mask operands directly; behavior should be equivalent but is implemented inconsistently.
- Result packing is compact and easy to misuse: outputs are byte-oriented integer vectors even when the source is wider BF16/FP16/FP32 lanes.

Study notes:
- The file is easiest to study by source type: BF16 block, FP16 block, FP32 block; then by rounding mode (`cvt` vs `cvtt`).
- This header is especially relevant for quantization/packing pipelines, since it converts directly into signed or unsigned 8-bit lanes.
