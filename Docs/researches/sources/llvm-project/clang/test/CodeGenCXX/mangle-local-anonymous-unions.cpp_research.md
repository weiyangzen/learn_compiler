# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-local-anonymous-unions.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-local-anonymous-unions.cpp`
Purpose: verifies mangling of local static anonymous-union members and numbering of repeated member names. `f0()` creates several anonymous unions with members `a/c/e`, including one in a dead `if (0)` branch, and `nop()` covers nested empty anonymous unions. Integration role: ensures local static data emitted from anonymous unions gets stable unique names under Itanium. Risk/study: omitted/dead scopes still affect numbering logic, so this is mainly a collision-avoidance regression.
