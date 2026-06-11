# Research: sources/llvm-project/clang/test/SemaCXX/builtin_templates_invalid_parameters.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin_templates_invalid_parameters.cpp`
Purpose: negative testing for builtin templates such as `__type_pack_element` and `__make_integer_seq`. Important symbols: `error_expansion`, `too_many_args`, `too_few_args`, `bis`. Dependencies/config: C++11 verify test. Integration role: checks argument-count validation, illegal pack expansion into non-pack parameters, and error recovery after invalid aliases. Risks/study notes: explicitly guards against hidden-source crashes / bad recovery.
