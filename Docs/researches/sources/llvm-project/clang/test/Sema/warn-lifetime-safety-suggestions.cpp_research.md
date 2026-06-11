# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-safety-suggestions.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-suggestions.cpp`
- Purpose: end-to-end suggestion/inference suite for adding `[[clang::lifetimebound]]` in headers and sources, including cross-TU and intra-TU cases and downstream dangling diagnostics that become possible once inference exists.
- Important symbols/config: split-file setup with `test_header.h` and `test_source.cpp`; uses `-flifetime-safety-inference`, TU analysis, and `-fixit`; covers free functions, methods returning `this`/fields, templates, lambdas, constructors capturing parameters, `make_unique`, `new`, arrays, and several negative cases.
- Dependencies/integration: bridges suggestion generation with actual lifetime checking; header declarations are intentionally left unannotated so Clang suggests edits at the correct boundary.
- Risks/study notes: this is the broadest suggestion-spec file and contains many documented gaps, especially around setter-field `lifetime_capture_by(this)` suggestions and some template/specialization nuances. It is useful both for inference behavior and for verifying that inferred annotations unlock real dangling diagnostics.
