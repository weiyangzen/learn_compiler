# Research: sources/llvm-project/clang/test/DebugInfo/CXX/lpad-linetable.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/lpad-linetable.cpp`
Verifies a landing pad receives the line number of the closing brace of `main`, not an unrelated interior line, in exception-enabled C++98 code using `std::vector`. This is a focused cleanup-location test for synthesized EH regions; the risk is unusable debugger stepping around function epilogues.
