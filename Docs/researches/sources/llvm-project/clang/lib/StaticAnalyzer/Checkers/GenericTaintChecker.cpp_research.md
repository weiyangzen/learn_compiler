# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/GenericTaintChecker.cpp

Source group: `group-004992-c806623f046e`
Grouped report: `Docs/researches/groups/group-004992-c806623f046e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/GenericTaintChecker.cpp`
- Purpose and role: defines taint sources, propagators, filters, and sinks for the analyzer, and optionally emits “Use of Untrusted Data” reports when tainted data reaches sensitive operations.
- Important symbols and dependencies: `ArgSet`, `GenericTaintRule`, YAML-backed `TaintConfiguration` and `GenericTaintRuleParser`, `TaintArgsOnPostVisit` state, note tags for origin/propagation, large hardcoded `StaticTaintRules`, optional `DynamicTaintRules`, and extra logic for format strings, sockets, `stdin`, and `main` arguments in uncontrolled environments.
- Risks and study notes: rule coverage is curated and incomplete by nature; propagation for escaping pointers is conservative and shallow; reporting only happens when the reporter flavor is registered (`registerGenericTaintChecker`), while propagation can exist independently (`registerTaintPropagationChecker`); user YAML is validated only lightly and supplements, rather than structurally replacing, the built-in model.
