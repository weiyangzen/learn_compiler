# Research: sources/llvm-project/clang/test/Analysis/analyzer-stats/entry-point-stats.cpp

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/analyzer-stats/entry-point-stats.cpp`
Purpose: validates CSV export of entry-point statistics and its schema. Key symbols/config: `dump-entry-point-stats-to-csv="%t.csv"`, `%csv2json`, checked entries for `fib(unsigned int)` and `main(int, char **)`, explicit exclusion of `non_entry_point`. Integration role: locks tooling-facing telemetry fields and ensures only true entry points are emitted. Risk/study note: metric names here are effectively a machine-readable contract.
