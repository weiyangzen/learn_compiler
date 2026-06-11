# Research: sources/llvm-project/clang/test/SemaTemplate/deduction-crash.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/deduction-crash.cpp`
Purpose: collection of malformed-template crash reproducers spanning parsing, deduction, CTAD, partial specialization, and out-of-line specialization failures.

- Configuration: `%clang_cc1 -fsyntax-only %s -std=c++1z -verify`.
- Important symbols: many intentionally broken templates (`int_`, `ac`, `state_machine`, `pair`, `T1`, `T2`, etc.) plus PR/GH namespaces.
- Dependencies: parser recovery, template deduction, deduction guide synthesis, and specialization legality checks.
- Integration role: stability coverage; most tests assert Clang emits diagnostics instead of crashing or looping.
- Risks: intentionally ill-formed code means semantics are secondary; recovery ordering may affect downstream diagnostics.
- Study notes: useful subsections are `libcxx_test`/`PR14281_*` for template-template/NTTP deduction edge cases, `var_template_partial_spec_incomplete` for rejected variable template partial specialization, and `PR51872_part1` / `GH177545` for CTAD/parser crashes.
