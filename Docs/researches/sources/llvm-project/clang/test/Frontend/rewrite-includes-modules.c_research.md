# Research: sources/llvm-project/clang/test/Frontend/rewrite-includes-modules.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/rewrite-includes-modules.c`
Purpose: verifies `-frewrite-includes` cooperates with implicit modules. Important behavior is replacing included module headers with `#pragma clang module import dummy` while still wrapping the original `#include` in rewrite markers.
