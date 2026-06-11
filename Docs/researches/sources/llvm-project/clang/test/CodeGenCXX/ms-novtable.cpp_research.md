# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-novtable.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-novtable.cpp`
Purpose: checks `__declspec(novtable)` suppresses vftable emission for marked classes while normal classes still emit them. Key symbols are `A1/A2/B1/B2/C` and their expected present/absent `??_7...` globals. Dependencies/integration: MS extensions and virtual inheritance layouts. Risks/study notes: useful distinction between novtable on a base vs a derived class; suppression is selective, not contagious to unrelated types.
