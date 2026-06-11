# Research: sources/llvm-project/clang/test/Index/index-file.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-file.cpp`
Mixed C++ declaration-kind fixture for `-index-file`. Visible coverage includes a type alias, intentionally odd `extern "C"` template syntax, template/class/function specializations in `rdar14063074`, explicit instantiation in `crash1`, mutable fields in `B`, and constructor classification in `B`/`C`. Integration role is taxonomy and property labeling (`defaulted`, `copy constructor`, `move constructor`, `explicit`, `mutable`); study note: some constructs are deliberately malformed-looking regression inputs.
