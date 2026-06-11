# Research: sources/llvm-project/clang/test/Analysis/copypaste/labels.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/labels.cpp`
Negative tests for GNU label addresses and `goto` targets. The checker currently distinguishes actual label targets but cannot normalize equivalent code with renamed labels, which is documented as a FIXME.
