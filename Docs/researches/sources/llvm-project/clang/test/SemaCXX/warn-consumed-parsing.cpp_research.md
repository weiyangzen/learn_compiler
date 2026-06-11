# Research: sources/llvm-project/clang/test/SemaCXX/warn-consumed-parsing.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-consumed-parsing.cpp`
Purpose: companion parsing/attribute-validation test for consumed-analysis annotations, checking arity, placement, supported state names, class applicability, and consumable-class prerequisites. Important symbols are attribute macros, `AttrTester0`-`AttrTester3`, `returnTypestateTester*`, and `Status`. Integration role: front-end validation before the dataflow analysis runs. Study note: comments note a current layering quirk where some diagnostics come from the analysis instead of attribute parsing.
