# Research: sources/llvm-project/clang/test/SemaCXX/complex-overload.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/complex-overload.cpp`
Purpose: overload-resolution coverage involving complex and real types. Important symbols: multiple `foo` overload sets, `promote_or_convert*`, `convert4`. Dependencies/config: verify test. Integration role: checks that complex overloads are preferred where appropriate, surprising implicit complex-to-real conversions remain rejected, and ambiguous promotion paths are diagnosed. Risks/study notes: conversion ranking between complex promotions and real conversions is the key study point.
