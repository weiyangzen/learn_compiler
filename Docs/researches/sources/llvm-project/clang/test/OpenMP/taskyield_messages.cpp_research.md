# Research: sources/llvm-project/clang/test/OpenMP/taskyield_messages.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskyield_messages.cpp`
- Purpose: diagnostic coverage for invalid `taskyield` clauses and illegal immediate-substatement placement.
- Important symbols/config: template and non-template cases reject `allocate` and `untied`, warn on unknown trailing tokens, and repeat the same control-flow and label placement matrix used by `taskwait`; an extra `if (1) label2:` case probes label interaction.
- Integration/risk/study notes: useful for comparing directive-placement rules across “standalone” directives; risk is mainly wording drift in parser diagnostics.
