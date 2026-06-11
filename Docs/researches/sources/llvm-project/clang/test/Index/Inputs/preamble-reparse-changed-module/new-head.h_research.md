# Research: sources/llvm-project/clang/test/Index/Inputs/preamble-reparse-changed-module/new-head.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/preamble-reparse-changed-module/new-head.h`
Variant of the previous header where `I` exposes `call_me_new` instead. Risk under test is stale module/preamble caching across header content changes.
