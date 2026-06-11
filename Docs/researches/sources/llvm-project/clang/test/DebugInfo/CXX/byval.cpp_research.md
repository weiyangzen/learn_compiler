# Research: sources/llvm-project/clang/test/DebugInfo/CXX/byval.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/byval.cpp`
Purpose: assembly-level regression that by-value parameters retain debug names, especially `missing_arg`. Key symbols are `DAG`, `EVT`, `VAL`, `get`, and the parameter `missing_arg`. Study note: this predates IR-centric checks and is mostly about parameter-presence in emitted debug records.
