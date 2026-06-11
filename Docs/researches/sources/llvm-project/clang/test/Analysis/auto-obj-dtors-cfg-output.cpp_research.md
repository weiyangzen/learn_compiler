# Research: sources/llvm-project/clang/test/Analysis/auto-obj-dtors-cfg-output.cpp

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/auto-obj-dtors-cfg-output.cpp`
Purpose: exhaustive CFG golden test for automatic object destructors, temporary lifetime extension, aggregates, jumps, scopes, loops, and exceptions across C++98/C++11 and warning-vs-analyzer CFG flavors. Key symbols/config: class `A`, `cfg-rich-constructors` toggles, many `CHECK/WARNINGS/ANALYZER` prefixes, exceptions enabled. Integration role: a core contract for CFG lifetime semantics consumed by both Sema and the static analyzer. Risk/study note: extremely brittle but high-value; inline `FIXME`s mark known CFG oddities.
