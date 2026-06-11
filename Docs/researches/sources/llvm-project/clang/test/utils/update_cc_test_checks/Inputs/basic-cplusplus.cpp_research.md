# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/basic-cplusplus.cpp

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/basic-cplusplus.cpp`
- Purpose: cross-target C++ fixture for `update_cc_test_checks.py`, exercising constructors, destructors, inline members, and static functions.
- Important symbols/configuration: `class Foo`, inline and out-of-line member definitions, `[[clang::noinline]] static_noinline_fn`, and four RUN lines for ELF/Mach-O/MSVC/MinGW.
- Dependencies/integration: ensures generated checks handle target-specific mangling/IR while still finding inline-generated functions.
- Risks/study notes: comments show the updater embeds `UTC_ARGS`; this file is good for studying how generated-function inclusion behaves across C++ ABIs.
