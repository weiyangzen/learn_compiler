# Research: sources/llvm-project/clang/test/CodeGenCXX/optnone-templates.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/optnone-templates.cpp`
Purpose: verifies `optnone` on template functions and on methods in primary templates vs partial specializations. Important symbols: `template_normal`, `template_optnone`, `template_normal_base`, `template_optnone_base`, and `container*` instantiation sites. Dependencies/integration: C++11, direct instantiation through ordinary calls. Risks/study notes: demonstrates that specialization definitions can add or remove `optnone` independently from the primary template.
