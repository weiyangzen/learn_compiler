# Research: sources/llvm-project/clang/test/Index/preamble-reparse-import.m-2.h

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/preamble-reparse-import.m-2.h`
Purpose: same pattern as `m-1.h`, but for macro `PARSED`. It is another duplicate-parse sentinel.

Important symbols/configuration: `#ifdef PARSED`, `#error parsed twice`, `#define PARSED 1`. Dependencies are external to this prompt. Risk/role match the previous helper header.

Study notes: these files are designed for import idempotence checks, not API behavior.
