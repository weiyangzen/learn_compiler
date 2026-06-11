# Research: sources/llvm-project/clang/include/clang/Frontend/ChainedDiagnosticConsumer.h

Source group: `group-004802-ff930e1cdc4a`
Grouped report: `Docs/researches/groups/group-004802-ff930e1cdc4a_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/ChainedDiagnosticConsumer.h`
- Purpose: defines `ChainedDiagnosticConsumer`, a small adapter that forwards every diagnostic to two consumers.
- Important symbols/configuration: constructors for owned-primary and borrowed-primary modes; `BeginSourceFile`, `EndSourceFile`, `HandleDiagnostic`, and `IncludeInDiagnosticCounts`; `anchor()` suggests an out-of-line key function for vtable emission.
- Dependencies: inherits from `DiagnosticConsumer` in `clang/Basic/Diagnostic.h`; uses `std::unique_ptr` for ownership.
- Integration role: composes diagnostic sinks, typically letting one consumer remain “primary” for counting/reporting semantics while teeing output to another sink.
- Risks: the non-owning `Primary` constructor requires the caller to maintain `Primary` lifetime. Ordering is intentional: begin goes primary then secondary, end goes secondary then primary, and diagnostic counts come only from `Primary`; changing that would alter frontend behavior.
- Study notes: simple header, but the ordering rules are the real contract. If diagnostics appear duplicated or counts look wrong, this class is a likely composition point to inspect.
