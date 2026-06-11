# Research: sources/llvm-project/clang/test/Analysis/NewDelete-custom.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDelete-custom.cpp`
Test for custom global/class `operator new` overloads. All overloads route to `allocator(size)` or accept custom placement parameters, and the file expects no diagnostics to show that inlined/custom allocators are not confused with built-in leak/zero-allocation rules. Important knob is rerunning with `-analyzer-config c++-allocator-inlining=false`.
