# Research: sources/llvm-project/clang/lib/Headers/lasxintrin.h

Source group: `group-004936-0e50148c3614`
Grouped report: `Docs/researches/groups/group-004936-0e50148c3614_research.md`

## `sources/llvm-project/clang/lib/Headers/lasxintrin.h`
Purpose: LoongArch LASX vector intrinsic header. The visible portion is a very large wrapper surface mapping 256-bit vector operations onto `__builtin_lasx_*` builtins.

- Important symbols/config: requires `__loongarch_asx`; includes `lsxintrin.h`; defines many vector typedefs (`v32i8`, `v8f32`, `__m256`, `__m256i`, `__m256d`) with explicit alignment variants. Optional conversion helpers appear under `__loongarch_asx_sx_conv`, and reciprocal-estimate helpers under `__loongarch_frecipe`.
- Dependencies: almost entirely builtin-backed, with hundreds of wrappers/macros for shifts, arithmetic, comparisons, saturating/narrowing ops, permutations, loads/stores, float math, conversions, and lane extraction/insertion.
- Integration role: this is the LoongArch analogue of a large SIMD intrinsic API, providing C-visible names and vector typedefs while preserving exact element widths and immediate-operand constraints through macros.
- Risks: ABI and codegen are highly sensitive to vector type layout/alignment. Many macro wrappers expect specific immediate ranges (`ui3`, `ui4`, `si10`, etc.) only documented in comments. The file is mechanically repetitive, so consistency bugs would be hard to spot manually; there is also visible duplicate typedef text for `v4f64`/`v4f64_d`.
- Study notes: treat this header as a generated or generation-style mapping layer; the interesting research axis is naming/typing conventions rather than per-function logic, since each wrapper is thin and repetitive.
