# Research: sources/llvm-project/clang/test/Sema/aarch64-incompat-sm-builtin-calls.cpp

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-incompat-sm-builtin-calls.cpp`
- Purpose: Sema regression test for AArch64 SME/SVE/NEON builtin call legality across `__arm_streaming`, `__arm_locally_streaming`, and `__arm_streaming_compatible` functions. The `RUN:` line enables `+sve`, `+sme`, `+sme2`, `+sve2`, `+neon`, `+bf16`, and `-Waarch64-sme-attributes`, then uses `-verify` to match expected diagnostics.
- Important symbols: functions like `incompat_neon_sm`, `incompat_sme_smc`, `missing_za`, `missing_zt0`, and lambda cases exercise `__builtin_neon_*`, `__builtin_sve_*`, SME intrinsics such as `svmops_za32_f32_m`, and state attributes like `__arm_inout("za")`, `__arm_new("za")`, `__arm_new("zt0")`.
- Dependencies/integration: depends on `arm_neon.h`, `arm_sme.h`, `arm_sve.h`; integrates with Clang’s target-attribute checking, builtin classification, and C++ lambda lowering rules.
- Risks/study notes: key edge cases are that lambdas are separate functions and do not inherit SME attributes unless explicitly annotated, locally-streaming SVE calls can warn on VL-dependent ABI hazards, and ZA/ZT0 state tracking is tested separately from streaming-mode legality.
