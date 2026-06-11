# Research: sources/llvm-project/clang/test/PCH/typo.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/typo.cpp`
Purpose: ensures typo-correction suggestions still work when the candidate declarations live in a PCH. It depends on `Inputs/typo.hpp`; misspellings `adjacent_list` and `Function` should suggest `boost::graph::adjacency_list` and `boost::function`. Integration role is name lookup and typo candidate collection over deserialized declarations.
