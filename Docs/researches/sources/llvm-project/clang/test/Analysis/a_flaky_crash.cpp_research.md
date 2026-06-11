# Research: sources/llvm-project/clang/test/Analysis/a_flaky_crash.cpp

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/a_flaky_crash.cpp`
Purpose: rare-crash regression for the static analyzer during diagnostic construction on a temporary `S()` in `true && bar(S())`. Key symbols/config: `S`, `bar(S)`, `foo()`, `expected-warning` on uninitialized `x`, and 256 repeated `%clang_analyze_cc1 -analyzer-checker=core -verify` run lines to amplify flakiness. Integration role: stress-tests analyzer stability rather than semantic depth. Risk/study note: intentionally flaky by comment; failures may indicate earlier latent breakage, not only the latest change.
