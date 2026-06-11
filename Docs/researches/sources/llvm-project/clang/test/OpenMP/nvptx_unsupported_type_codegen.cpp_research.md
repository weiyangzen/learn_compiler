# Research: sources/llvm-project/clang/test/OpenMP/nvptx_unsupported_type_codegen.cpp

Source group: `group-005891-8eb000debbd9`
Grouped report: `Docs/researches/groups/group-005891-8eb000debbd9_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_unsupported_type_codegen.cpp`
Purpose: ABI/codegen regression for OpenMP NVPTX device compilation when host-visible C++ types contain elements awkward for some device ABIs, specifically `__float128` / `ppc_fp128` and `__int128`.

Important symbols/configuration:
- `BIGTYPE` is `__float128` normally, `long double` on PPC via `_ARCH_PPC`.
- `struct T` contains `char`, `BIGTYPE`, `char`; `struct T1` contains `char`, two `__int128`s, `char`.
- `declare target` globals `a`, `f`, `a1`, `f1` force constructors/copies on device.
- Functions under check:
  - `foo(T a = T())` and `foo1(T1 a = T1())` validate by-value parameter lowering.
  - `bar()` / `bar1()` validate return-value ABI.
  - `baz()` / `baz1()` validate caller-side materialization.
- `RUN:` lines cover x86_64 and powerpc64le host bitcode paired with `nvptx64` device compilation using `-fopenmp-host-ir-file-path`.

Dependencies and integration role:
- Depends on host IR import during device compilation, so it exercises cross-target ABI translation rather than standalone device parsing.
- FileCheck asserts LLVM type formation:
  - `T` becomes a type containing `fp128` or `ppc_fp128`.
  - `T1` carries `i128` fields directly.
- Also checks how device functions expose such aggregates: `byval`, whole-aggregate returns, and `[6 x i64]` transport for `T`.

Risks:
- Highly ABI-sensitive: small layout or return convention changes will invalidate checks.
- The `T` return being modeled as `[6 x i64]` is especially target/lowering dependent and may shift if aggregate ABI rules change.
- Constructors/operators are only lightly exercised; this is primarily a lowering test, not semantic coverage.

Study notes:
- This file is useful for understanding how Clang bridges host-side C++ aggregate ABI into NVPTX-visible LLVM IR when native scalar support is uneven.
- `T` and `T1` cover two different stressors: exotic FP representation vs native-but-large integer aggregates.
