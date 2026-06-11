# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2p1_OR_sme_RP___sme.c

Source group: `group-006034-acb512fc7d16`
Grouped report: `Docs/researches/groups/group-006034-acb512fc7d16_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2p1_OR_sme_RP___sme.c`
Purpose: positive Sema test for builtins requiring `sve + (sve2p1|sme)` in ordinary code and just `sme` in streaming code. The single `RUN` line enables `+sme +sve`, so the file confirms these builtins are accepted without needing explicit `+sve2p1`.

Important symbols/configuration: `test`, `test_streaming`, and `test_streaming_compatible` cover integer `svclamp*`, predicate lane selection (`svpsel_lane_b{8,16,32,64}`), and the `svrevd*` family in merge/x/zeroing forms across BF16, FP16/32/64, MF8, signed, and unsigned vectors. `expected-no-diagnostics` shows all three contexts are meant to accept the calls.

Dependencies/integration role: direct dependency is `<arm_sve.h>` and the AArch64 registered target. In the test suite this isolates a narrower guard case where SME alone satisfies the streaming side of the property string.

Risks/study notes: the subtle point is the asymmetry between `guard` and `streaming_guard`; this file exists to catch regressions where the frontend incorrectly requires `sve2p1` even though `sme` should suffice. `svrevd*` dominates the surface, so it is a good probe for overloaded builtin gating across many element types.
