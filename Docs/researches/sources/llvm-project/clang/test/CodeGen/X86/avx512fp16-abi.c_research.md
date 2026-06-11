# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-abi.c

Source group: `group-005727-0cc24dde53e9`
Grouped report: `Docs/researches/groups/group-005727-0cc24dde53e9_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-abi.c`
Purpose: ABI classification regression test for `_Float16` aggregates on `x86_64-linux` with `+avx512fp16`, run in both C and C++ modes.

Important symbols/configuration:
- `half1`..`half5`, `floathalf*`, `halffloat`, `half2float`: probe how small half-only and mixed float/half structs are returned.
- `pr51813`, `pr51813_2`, `sf2`, `fs2`: exercise empty-struct members inside aggregates.
- `pr52011*`: check return ABI for aggregates mixing `float`/`double`/`_Float16` and empty members.
- `RUN` lines compare emitted LLVM IR with `FileCheck` for both C and C++.

Dependencies:
- Clang `_Float16` support and x86 ABI lowering.
- No external headers; this is pure frontend ABI coverage.

Integration role:
- Verifies how Clang classifies small aggregates into scalar/vector IR types such as `half`, `<2 x half>`, `<4 x half>`, `{ <4 x half>, half }`, `{ float, double }`, or `sret`.
- Explicitly captures C vs C++ differences when empty structs participate in layout/classification.

Risks:
- Very sensitive to ABI-classifier changes and empty-struct language semantics.
- The C/C++ divergence cases are easy to break because the same source layout is expected to lower differently.

Study notes:
- The visible pattern is: 1 half -> `half`, 2 halves -> `<2 x half>`, 3-4 halves -> `<4 x half>`, 5 halves -> split aggregate.
- Mixed `float` + `_Float16` cases are still expected to be packed into compact IR return forms.
- Empty struct members are the interesting edge case: C often stays vector-like, while C++ checks show different lowering and, in one case, `sret`.
