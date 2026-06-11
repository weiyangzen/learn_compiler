# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-member.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-member.cpp`
Wide-ranging template/member debug test covering member function templates (`add<2>`), nested member types (`outer<foo>::inner`), vtable holders in template types (`virt<elem>`), template params on globals/variable templates, and correct scope linkage for implicit special members. It integrates class completion, nested-context emission, and template parameter recording; the main risk is recursive type construction or misplaced scope on synthesized members.
