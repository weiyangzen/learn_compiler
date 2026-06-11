# Research: sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_addr_messages.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_addr_messages.cpp`
- Purpose: diagnostics suite for `use_device_ptr` and `use_device_addr` on `target data`, across OpenMP 4.5 and 5.1 behavior.
- Important symbols/config:
  - Repeated in class method, template, and `main` contexts to catch dependent and non-dependent cases.
  - `use_device_ptr` accepts only pointer or reference-to-pointer expressions (`k`, `z`) and rejects scalars, refs, arrays, objects, constants.
  - `use_device_addr` is entirely rejected in `omp45`, but in later mode also has semantic constraints:
    - `pp[1][1]` rejected because base-pointer is not a variable name / current-class data member.
  - Includes many parser error shapes: missing parens, empty clauses, bad tokens.
- Dependencies: version-gated OpenMP clause availability, semantic classification of valid pointer/address operands.
- Integration role: front-end guardrail for new `use_device_addr` syntax and longstanding `use_device_ptr` restrictions.
- Risks: duplicated coverage makes maintenance noisy, but also catches template-instantiation-specific regressions.
- Study notes: this is the clearest source in the subset for the operand-category rules of both clauses.
