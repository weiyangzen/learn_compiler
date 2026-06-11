# Research: sources/llvm-project/clang/test/DebugInfo/CXX/bpf-structors.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/bpf-structors.cpp`
Purpose: BPF-target regression that constructor-mode debug info still marks virtual destructors correctly. Key symbol is declaration of `Foo::~Foo` reached through derived `Bar`. Integration is BPF target + constructor DI mode interaction.
