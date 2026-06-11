# Research: sources/llvm-project/clang/test/SemaOpenACC/set-construct.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/set-construct.cpp`
Purpose: semantic validation for OpenACC `set` clauses and required clause presence. Important symbols: `NotConvertible`, `AmbiguousConvert`, `ExplicitConvertOnly`, `getS/getI`; they exercise integer-conversion and contextual-bool paths. Dependencies: `-fopenacc -verify`. Integration role: locks rules that `set` needs at least one of `default_async/device_num/device_type`, forbids duplicates, and restricts `device_type` to one architecture. Risks: conversion diagnostics are shared with generic Clang conversion code, so wording shifts can ripple here. Study notes: `set` is mostly clause-presence plus integer-expression checking.
