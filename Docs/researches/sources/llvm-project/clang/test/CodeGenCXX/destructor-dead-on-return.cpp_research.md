# Research: sources/llvm-project/clang/test/CodeGenCXX/destructor-dead-on-return.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/destructor-dead-on-return.cpp`
Purpose: verifies which destructors receive `dead_on_return` based on layout and optimization settings. Important symbols are `Foo`, `Bar`, `BarInheritsFoo`, `BarVirtualInheritsFoo`, and `Empty`; `CHECK` vs `NO-LIFETIME-DSE` distinguishes attribute emission when lifetime DSE is enabled. Risk: tied to object-size reasoning and optimizer contracts, especially around virtual inheritance where `dead_on_return` is intentionally omitted.
