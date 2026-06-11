# Research: sources/llvm-project/clang/test/Sema/redefinition-same-header.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/redefinition-same-header.c`
Driver + Sema regression for repeated inclusion of an unguarded header created in `RUN` lines. It expects the redefinition error plus notes pointing at multiple include sites and suggesting include guards or `#pragma once`. Integration role is include-stack diagnostic quality.
