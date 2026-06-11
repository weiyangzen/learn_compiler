# Research: sources/llvm-project/clang/lib/Headers/s390intrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/s390intrin.h`
Purpose: umbrella include for SystemZ intrinsic families.

Important symbols/configuration:
- Errors unless `__s390__` is defined.
- Conditionally includes `htmintrin.h` when `__HTM__` and `vecintrin.h` when `__VEC__`.

Dependencies:
- Entirely dependent on target feature macros and the included subsystem headers.

Integration role:
- Aggregation point rather than implementation; central entry for s390-specific intrinsic subheaders.

Risks:
- Feature-conditional include behavior means available APIs vary widely by compilation flags.
- No declarations of its own.

Study notes:
- This file is purely wiring.
- In repository study, it marks how Clang organizes SystemZ intrinsics into HTM and vector subsets.
