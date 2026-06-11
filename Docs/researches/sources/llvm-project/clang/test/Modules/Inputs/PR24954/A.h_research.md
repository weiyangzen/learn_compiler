# Research: sources/llvm-project/clang/test/Modules/Inputs/PR24954/A.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR24954/A.h`
Includes `B.h` and defines template `Expr::print` streaming `B::setw(42)` and `B::endl` to `basic_ostream`. Role is operator lookup/friend resolution regression. Risk/study: dependent `operator<<` overload set is the focus.
