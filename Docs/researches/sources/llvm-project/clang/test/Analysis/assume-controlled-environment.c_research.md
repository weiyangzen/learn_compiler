# Research: sources/llvm-project/clang/test/Analysis/assume-controlled-environment.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/assume-controlled-environment.c`
Purpose: verifies that `getenv` results are tainted by default and trusted when `assume-controlled-environment=true`. Key symbols/config: dual run lines, `EXPECT_NO_WARNINGS`, `foo`, `optin.taint`, `debug.TaintTest`. Integration role: tests a config knob that changes the analyzer’s trust boundary for environment data. Risk/study note: small but security-relevant policy surface.
