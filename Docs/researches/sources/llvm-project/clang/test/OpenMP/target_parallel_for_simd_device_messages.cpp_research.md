# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_device_messages.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_device_messages.cpp`
Purpose: validates `device(...)` clause parsing and semantic restrictions.

Important symbols/configuration:
- Checks missing parens, extra tokens, type errors, duplicate `device`, undeclared names, and allowed negative special values.
- Explicitly accepts `-2` (`omp_invalid_device`) and `-1` (`omp_initial_device`) and rejects other negative integers.
- `-fopenmp-version=52` is used for both OpenMP and SIMD-only modes.

Dependencies/integration role:
- Covers clause expression typing and device-number semantic checks in Sema.
- Confirms special OpenMP runtime constants are recognized by value.

Risks:
- If the implementation changes how special device constants are modeled, these exact integer checks may need updates.

Study notes:
- Short, focused file for the accepted domain of `device(...)`.
