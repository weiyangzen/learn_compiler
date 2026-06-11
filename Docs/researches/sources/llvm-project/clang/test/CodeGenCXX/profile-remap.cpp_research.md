# Research: sources/llvm-project/clang/test/CodeGenCXX/profile-remap.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/profile-remap.cpp`
Positive profile-remapping test for sample and instrumented profiles on `Foo::function(X)`. It checks remapped `function_entry_count` and branch weights metadata; risk is incorrect name remapping or inconsistent sample-vs-instrumented weighting behavior.
