# Research: sources/llvm-project/llvm/include/llvm/Support/PrettyStackTrace.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/PrettyStackTrace.h`
- Purpose: RAII-based crash-context stack that augments fatal error reporting with human-readable “what was the program doing” frames.
- Key symbols: `EnablePrettyStackTrace`, `EnablePrettyStackTraceOnSigInfoForThisThread`, bug-report message setters, abstract `PrettyStackTraceEntry`, concrete `PrettyStackTraceString`, `PrettyStackTraceFormat`, `PrettyStackTraceProgram`, and save/restore state helpers.
- Dependencies/integration/risk: depends on `raw_ostream` and `SmallVector`; intended to integrate with signal/crash handling. Risk: entries are stack-structured and stateful; misuse across crash-recovery boundaries is why `SavePrettyStackState`/`RestorePrettyStackState` exist.
