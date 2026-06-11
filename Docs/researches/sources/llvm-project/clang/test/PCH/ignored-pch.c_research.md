# Research: sources/llvm-project/clang/test/PCH/ignored-pch.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/ignored-pch.c`
Purpose: verifies `-ignore-pch` suppresses both PCH creation and PCH use across many related options, and that AST dumps differ accordingly. Important symbols are `#pragma hdrstop`, include of `Inputs/ignored-pch.h`, and `main()`. Dependencies/integration: driver/frontend option gating for all PCH-related modes. Risk/study note: broad option matrix test; failures are about command behavior, not AST semantics.
