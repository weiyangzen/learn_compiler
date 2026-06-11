# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-i16i64.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-i16i64.c`
This file covers 16-bit integer inputs accumulating into ZA64 under `+sme-i16i64 +sme-mop4 +sme2`. It enumerates signed/unsigned combinations across explicit `1x1/1x2/2x1/2x2` spellings and overloaded `svmop4a_za64`/`svmop4s_za64`, using `svint16*` and `svuint16*` operand families. The visible logic is purely Sema gating: all calls must fail outside `__arm_streaming`, and all must succeed inside it. Integration role is strong overload-surface coverage for mixed signedness handling under a feature-specific extension. Risk is volume over depth: many combinations are listed, but no test stresses ambiguous overloads or wrong-feature diagnostics.
