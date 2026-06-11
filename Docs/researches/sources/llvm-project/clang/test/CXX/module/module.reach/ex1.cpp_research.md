# Research: sources/llvm-project/clang/test/CXX/module/module.reach/ex1.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/module/module.reach/ex1.cpp`
Purpose: standard-inspired reachability example where an exported forward declaration of `B` is visible but its definition, imported non-exportedly, is not reachable to importers. `M.cppm` can define and use `B`, but `X.cppm` cannot instantiate object/default-argument uses requiring the definition. Integration/risk: this is the canonical “visible name, unreachable definition” module test.
