# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-external-attr-grammar.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-external-attr-grammar.cpp`
Purpose: grammar validation that `sycl_external` takes no arguments. Important symbols: `bad1`..`bad4`. Dependencies: host and device SYCL. Integration role: pins attribute-argument parsing diagnostics. Risks: one FIXME notes current diagnostic quality is imperfect. Study notes: this is parser-focused, not semantic.
