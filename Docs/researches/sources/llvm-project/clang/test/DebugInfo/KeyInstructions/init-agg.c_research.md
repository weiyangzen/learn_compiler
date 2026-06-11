# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-agg.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-agg.c`
Purpose: verifies aggregate initialization gets key-instruction metadata on semantic stores/copies, not on incidental address-computing GEPs. Important pieces are `llvm.memcpy`, `llvm.memset`, element stores, `-ftrivial-auto-var-init=pattern`, and `implicit-check-not atomGroup/atomRank`; integration covers C and C++ frontends. Risk/study: this is sensitive to IR shape for large/constant aggregates and to whether trivial auto-init stores accidentally become key instructions.
