# Research: sources/llvm-project/clang/test/Analysis/analyze-function-guide.cpp

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/analyze-function-guide.cpp`
Purpose: tests user guidance diagnostics for incorrect `-analyze-function` usage in C vs C++, plus behavior when only syntax-only analysis is enabled. Key symbols/config: `fizzbuzz`, multiple `%clang_analyze_cc1` run lines with `FileCheck` prefixes, advice strings about parameter lists and `-analyzer-display-progress`, `debug.DumpDominators` case. Integration role: validates frontend UX around single-function analysis selection. Risk/study note: message wording is effectively pinned here.
