# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-external-attr.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-external-attr.cpp`
Purpose: main semantic validator for `sycl_external`. Important symbols: many functions `func1`..`func9`, `foo/goo/hoo/joo/boo`, classes `A/B/C/D`, pointer/ref-return and parameter cases, template `fun6`. Dependencies: SYCL host/device across C++17/20. Integration role: enforces external linkage, first-declaration rule, no `main`, no deleted functions, and documents current behavior/limitations around templates and internal-linkage types. Risks: several FIXME comments mark known non-ideal behavior; this file may change as semantics are refined. Study notes: separate “must be externally linkable” from “attribute placement across redeclarations”.
