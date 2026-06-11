# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve-bfscale___sme_AND_sve-bfscale_AND_sme2.c

Source group: `group-006035-d6cb587de9ed`
Grouped report: `Docs/researches/groups/group-006035-d6cb587de9ed_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve-bfscale___sme_AND_sve-bfscale_AND_sme2.c`
- Purpose: verifies feature-dependent acceptance of bf16 scaling intrinsics, with base availability under `sve+sve-bfscale` and streaming acceptance only when `sme+sme2+sve-bfscale` is also enabled.
- Important symbols/config: `svscale_bf16_{m,x,z}`, overloaded `svscale_{m,x,z}`, and `_n_bf16_` forms; operand coverage includes scalar `int16_t` and vector `svint16_t` scale factors. The header `Properties` line is the concise specification for expected guards.
- Dependencies: `arm_sve.h`, AArch64 target registration, `svbfloat16_t`, `svint16_t`, `svbool_t`, and lit `-verify` prefixes on the `RUN:` lines.
- Integration role: narrower than the bf16 arithmetic file, but it exercises overloaded resolution plus mode gating for one intrinsic family, which helps isolate regressions in feature tables or builtin metadata.
- Risks/study notes: small surface area means less redundancy for catching accidental omission of variants; the test’s main value is the matrix of function mode vs. feature set, not algorithmic behavior.
