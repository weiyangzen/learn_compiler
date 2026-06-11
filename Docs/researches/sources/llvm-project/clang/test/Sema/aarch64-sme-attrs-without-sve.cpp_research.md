# Research: sources/llvm-project/clang/test/Sema/aarch64-sme-attrs-without-sve.cpp

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme-attrs-without-sve.cpp`
Purpose: verifies interaction between SME streaming attributes and SVE vector-type legality when SVE is not enabled for general non-streaming use.

Important symbols/configuration: includes `<arm_sme.h>` and uses `svint32_t` inside streaming and non-streaming functions. Expected failures are attached to uses in non-streaming contexts, including lambda captures/returns. Comments document a previously confusing diagnostic involving capture addresses.

Dependencies/integration: compiled with `+sme` only, not `+sve`. It exercises the rule that SVE types are allowed in streaming functions but rejected in non-streaming ones.

Risks/study notes: lambda capture behavior is nuanced. The `FIXME` on returning `&a` shows an acknowledged over-restriction, so this file also acts as a marker for known frontend limitations.
