# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/explicit-template-instantiation.cpp

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/explicit-template-instantiation.cpp`
- Purpose: checks explicit template instantiation handling in generated checks.
- Important symbols/configuration: templates `Foo`, `Bar`, `Baz`; explicit instantiations for `Foo<char>`, `Foo<short>`, `Bar<int>`, `Baz<long>`.
- Dependencies/integration: comments specify expected behavior around implicit vs explicit specialization coverage.
- Risks/study notes: useful for studying whether updater-generated checks over-include implicit instantiations.
