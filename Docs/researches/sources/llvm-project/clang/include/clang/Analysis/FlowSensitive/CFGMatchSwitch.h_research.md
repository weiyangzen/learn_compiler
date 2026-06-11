# Research: sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/CFGMatchSwitch.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/CFGMatchSwitch.h`
- Purpose: adapts AST matcher-based dispatch to CFG elements.
- Important symbols/configuration: `CFGMatchSwitch<State, Result>` is a callable over `CFGElement`; `CFGMatchSwitchBuilder` supports `CaseOfCFGStmt` and `CaseOfCFGInit`, then `Build()` dispatches on `CFGElement::Kind`.
- Dependencies/integration/risks/study notes: layered on top of `MatchSwitch.h`, `CFG`, and `ASTContext`; used by transfer/diagnoser code to keep element handling declarative; only statement-like and initializer kinds are handled, so other CFG element kinds silently return default-constructed `Result`.
