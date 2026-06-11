# Research: sources/llvm-project/clang/test/Analysis/use-after-move.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/use-after-move.cpp`
- `Purpose:` Main behavioral suite for the `cplusplus.Move` checker.
- `Key symbols/config:` Multiple run lines vary `WarnOn`, exploration strategy, and checker combinations; `A`, `B`, `C`, STL fields, `std::unique_ptr`, templates, loops, branches, sequencing, subregions, and interprocedural calls are all exercised.
- `Dependencies/integration:` Also uses `core`, `cplusplus.SmartPtrModeling`, and `debug.ExprInspection`; one run checks emitted `checker_messages`.
- `Risks/study notes:` This file documents most checker heuristics: reinitialization, move-safe methods, reset-like methods, local/global/member handling, path exclusivity, sequencing rules, and when smart pointers should produce null-deref reports instead of generic move warnings.
