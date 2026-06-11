# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx-builtins.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx-builtins.c`
Purpose: partial mirror of Clang’s AVX builtin tests, focused on undef-producing helpers and shuffle-based AVX intrinsics.

Important symbols/configuration: `+avx`, freestanding, strict vector conversions, both C/C++; functions cover `_mm256_undefined_*`, blend/shuffle/permute operations, and `insertf128` for `pd/ps/si256`. CIR mostly checks `cir.const #cir.zero`, `cir.cast bitcast`, and `cir.vec.shuffle`; LLVM/OGCG check concrete shuffle masks.

Dependencies/integration role: depends on `<immintrin.h>` builtin wrappers and validates CIR’s preference for explicit vector IR over opaque x86 intrinsics where possible.

Risks/study notes: comments explicitly say support is incomplete relative to upstream Clang tests, so coverage is selective. “Undefined” builtins are currently modeled as zero/zeroinitializer here, which is an implementation detail worth tracking if semantics are tightened later.
