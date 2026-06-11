# Research: sources/llvm-project/clang/test/SemaOpenACC/wait-construct.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/wait-construct.cpp`
Purpose: semantic validation for standalone `wait` directive arguments. Important symbols: conversion helper structs, `arr`, template `TestInst<T>`, `HasInt`. Dependencies: `-fopenacc -verify`. Integration role: covers integer-expression enforcement for wait queues/devnum, ambiguous/explicit conversion rejection, `async` and `if` clause typing, and template-instantiation paths. Risks: several diagnostics come from generic conversion machinery, not OpenACC-specific code. Study notes: compare wording with `update` wait diagnostics; same conceptual checks, different directive spelling.
