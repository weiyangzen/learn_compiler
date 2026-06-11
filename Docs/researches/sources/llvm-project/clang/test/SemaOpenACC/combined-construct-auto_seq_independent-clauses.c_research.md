# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-auto_seq_independent-clauses.c

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-auto_seq_independent-clauses.c`
Purpose: exhaustive clause-compatibility matrix for `auto`, `seq`, and `independent` on `parallel loop`. It checks pairwise exclusivity among those three, `seq` incompatibility with `gang`/`worker`/`vector`, and then a long allowed/forbidden inventory of other clauses including deprecated aliases. Dependencies: many OpenACC clause parsers, modifier diagnostics, and clause-appertainment rules. Integration role: regression net for combined-construct clause composition and directive-specific clause validity. Risk/study note: extremely broad and diagnostic-heavy; any change in clause tables, deprecation policy, or ordering of duplicate diagnostics can break it.
