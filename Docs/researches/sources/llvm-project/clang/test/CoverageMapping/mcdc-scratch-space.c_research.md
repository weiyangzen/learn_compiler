# Research: sources/llvm-project/clang/test/CoverageMapping/mcdc-scratch-space.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-scratch-space.c`
Purpose: checks MC/DC mapping when expressions are formed through builtin macros and token-pasting macros that force scratch-space/source-location remapping. Key config is `-std=c99 -fcoverage-mcdc`; symbols `PRE`, `POST`, `pre_foo`, `bar_post` drive `Expansion` and cross-file `Branch` checks. Risk: macro expansion file indices and location plumbing are fragile, so this is mostly guarding source-manager integration rather than boolean semantics alone.
