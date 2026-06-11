# Research: sources/llvm-project/clang/test/OpenMP/target_enter_data_depend_messages.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_depend_messages.cpp`
Purpose: Negative parser/sema coverage for `depend` on `target enter data` across OpenMP 4.5, 5.0, and 5.1.

Important symbols/configuration: Uses duplicated cases in both `tmain` and `main` to validate template instantiation diagnostics as well as non-template behavior. The test exercises malformed clause syntax, wrong dependence kinds, non-lvalues, invalid array sections, vector elements, undeclared/incomplete types, and version-specific accepted keywords (`depobj`, `inoutset`).

Dependencies/integration role: This guards Sema diagnostics and standard-version gating rather than codegen. `-verify=expected,omp4/omp5/omp51` encodes different wording/acceptance rules by spec version.

Risks/study notes: Diagnostic text is intentionally exact and brittle. Useful for studying which expressions count as valid depend operands in Clang, especially the distinction between addressable lvalues, array sections, and invalid shaped/vector expressions.
