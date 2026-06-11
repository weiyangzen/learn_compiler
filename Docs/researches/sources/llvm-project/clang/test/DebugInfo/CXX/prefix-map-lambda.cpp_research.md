# Research: sources/llvm-project/clang/test/DebugInfo/CXX/prefix-map-lambda.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/prefix-map-lambda.cpp`
Checks that `-fdebug-prefix-map` rewrites source paths embedded inside synthesized lambda names used in template instantiation debug names. It is a compact privacy/reproducibility test for path remapping in debug type/function names, not just file tables.
