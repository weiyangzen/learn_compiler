# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-explicit-specialization.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-explicit-specialization.cpp`
Exercises explicit-instantiation and extern-template completeness rules across `a`..`k`, checking when specialized template types are omitted, forward-declared, or fully defined; it also reruns in line-only modes to ensure no crash. This is a subtle integration test between template instantiation state and limited/constructor debug emission, with `b/c/d/e/f/g/i/j/k` illustrating different completeness triggers.
