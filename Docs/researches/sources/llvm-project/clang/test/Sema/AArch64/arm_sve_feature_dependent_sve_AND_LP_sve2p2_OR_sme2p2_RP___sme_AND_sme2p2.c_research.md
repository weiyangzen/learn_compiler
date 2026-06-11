# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2p2_OR_sme2p2_RP___sme_AND_sme2p2.c

Source group: `group-006034-acb512fc7d16`
Grouped report: `Docs/researches/groups/group-006034-acb512fc7d16_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2p2_OR_sme2p2_RP___sme_AND_sme2p2.c`
Purpose: mixed positive/negative Sema test for builtins with `guard="sve,(sve2p2|sme2p2)"` but `streaming_guard="sme,sme2p2"`. Non-streaming code should accept them; streaming and streaming-compatible code should reject them.

Important symbols/configuration: `test` calls `svcompact*` and `svexpand*` across BF16, FP16/32/64, MF8, and integer vector types with no expected errors. `test_streaming` and `test_streaming_compatible` annotate every call with `guard-error` expecting “builtin can only be called from a non-streaming function”. The first `RUN` uses `-verify=guard`, separating those diagnostics from the second all-clear run with `+sme2p2`.

Dependencies/integration role: depends on `<arm_sve.h>` and Clang verify categories. Its integration role is specifically to validate streaming-mode restrictions, not just feature presence.

Risks/study notes: this is one of the clearer examples of how the suite distinguishes availability from context legality. The repeated guard errors are intentional; if one disappears or changes wording, it likely signals a frontend regression in streaming builtin classification.
