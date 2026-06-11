# Research: sources/llvm-project/clang/test/Analysis/analyzer-enabled-checkers.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/analyzer-enabled-checkers.c`
Purpose: snapshot of the default enabled-checker list as seen through the driver. Key symbols/config: `%clang --analyze`, `-analyzer-list-enabled-checkers`, long ordered `CHECK` list, trivial `main()`. Integration role: documents default checker policy and driver/analyzer wiring. Risk/study note: churn is expected whenever default checker sets change.
