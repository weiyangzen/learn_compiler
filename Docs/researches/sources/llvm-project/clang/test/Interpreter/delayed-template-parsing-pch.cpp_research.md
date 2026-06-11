# Research: sources/llvm-project/clang/test/Interpreter/delayed-template-parsing-pch.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/delayed-template-parsing-pch.cpp`
Purpose: verifies delayed template parsing plus PCH serialization/deserialization works with and without incremental extensions. Important symbols/config: `ft1`, `ft2`, `f1`, `f2`, `-fpch-instantiate-templates`, include-guard split on `PCH`. Integration: exercises template instantiation from serialized ASTs in two compiler modes. Risk/study: good boundary test between late parsing and PCH replay.
