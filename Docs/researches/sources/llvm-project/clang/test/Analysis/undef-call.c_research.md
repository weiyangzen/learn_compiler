# Research: sources/llvm-project/clang/test/Analysis/undef-call.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/undef-call.c`
- `Purpose:` CTU crash regression for indirect calls with no recoverable runtime definition.
- `Key symbols/config:` Enables `experimental-enable-naive-ctu-analysis=true`; `main()` calls uninitialized function pointer `s.fp()` from a local struct.
- `Dependencies/integration:` The important interaction is between indirect-call modeling and CTU lookup.
- `Risks/study notes:` Expected result is only stability: no diagnostics, no crash in `AnyFunctionCall::getRuntimeDefinition`.
