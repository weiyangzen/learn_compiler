# Research: sources/llvm-project/clang/test/CodeGen/X86/avx-builtins.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx-builtins.c`
- Purpose: broad conformance/regression suite for AVX builtin lowering, covering IR selection, constexpr folding, ABI-sensitive behavior, and immediate-operand handling across C/C++ and several triples.
- Configuration: RUN matrix spans x86_64/i386 Darwin, Windows MSVC mode, signed-char variants, and the experimental constant interpreter. `-flax-vector-conversions=none` keeps type mismatches visible.
- Important symbols: hundreds of `test_mm*` wrappers exercise arithmetic, comparisons, casts, loads/stores, broadcasts, shuffles/permutations, insert/extract, mask load/store, min/max, test instructions, zeroing, and rounding. `TEST_CONSTEXPR(...)` calls use helper matchers such as `match_m256`, `match_m256d`, `match_m256i` to validate constant evaluation results.
- Dependencies: `<immintrin.h>`, `"builtin_test_helpers.h"`, FileCheck prefixes `CHECK`, `X86`, `X64`; many checks bind directly to LLVM intrinsics like `llvm.x86.avx.*`, generic vector IR ops, or `llvm.sqrt`/`llvm.roundeven`.
- Integration role: this is the main front-end AVX builtin coverage file, mapping source intrinsics to expected LLVM IR patterns and verifying that constexpr support matches runtime lowering semantics.
- Risks/study notes: brittle by design because it encodes exact IR idioms such as `freeze`, `shufflevector`, `bitcast`, and lane ordering; useful study clusters are compare predicate mapping, lane-crossing permutes, alignment-sensitive load/store builtins, and value-preserving casts versus zero-/poison-extending forms.
