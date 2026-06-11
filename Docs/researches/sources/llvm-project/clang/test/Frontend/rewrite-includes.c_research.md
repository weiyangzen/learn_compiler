# Research: sources/llvm-project/clang/test/Frontend/rewrite-includes.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/rewrite-includes.c`
Purpose: comprehensive golden test for `-frewrite-includes`. Important coverage includes ordinary includes, macro-named includes, commented/indented includes, `#pragma once`, include guards, `__has_include(_next)`, `#include_next`, system-header markers, and `-P` output; integration risk is high because the check file is exact and formatting-sensitive, but it is the central study artifact for rewrite semantics.
