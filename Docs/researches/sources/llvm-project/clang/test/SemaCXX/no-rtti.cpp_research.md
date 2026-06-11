# Research: sources/llvm-project/clang/test/SemaCXX/no-rtti.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no-rtti.cpp`
Stricter RTTI test for `-fno-rtti`: `typeid(int)` and `dynamic_cast<B*>` must error, while `dynamic_cast<void*>` stays allowed because it does not need RTTI. Important symbols are polymorphic `A` / `B`. Integration role is front-end gating of RTTI-required language features; ABI relevance is explicit since RTTI generation is disabled.
