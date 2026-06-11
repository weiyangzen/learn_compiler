# Research: sources/llvm-project/clang/test/CodeGenCXX/ext-int-vector-abi.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ext-int-vector-abi.cpp`

- Purpose: checks ABI lowering and mangling of `_BitInt` vector/ext-vector types relative to equivalent builtin integer vector types across Linux/Windows and 32/64-bit ABIs.
- Important symbols/config: many overloaded `ManglingTestRetParam` functions over `_BitInt`-based vectors and builtin integer vectors; check prefixes `LIN64/LIN32/WIN64/WIN32`.
- Dependencies/integration: exercises calling convention classification, coercion vs byval passing, and both Itanium/MSVC mangling for vectorized extended integers.
- Risks/study notes: the core point is ABI parity with builtin integer vectors of matching shape. Differences across targets are deliberate and instructive, especially small vectors coerced to scalars on some ABIs.
