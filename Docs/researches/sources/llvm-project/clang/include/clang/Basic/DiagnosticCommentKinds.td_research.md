# Research: sources/llvm-project/clang/include/clang/Basic/DiagnosticCommentKinds.td

Source group: `group-004788-a46a4883299c`
Grouped report: `Docs/researches/groups/group-004788-a46a4883299c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticCommentKinds.td`
- Purpose: TableGen definitions for documentation/comment parsing diagnostics under component `Comment`.
- Important symbols/config: nested `let CategoryName = "Documentation Issue"`; diagnostics cover HTML parsing/semantics, command misuse, `\param`, `\tparam`, `\returns`, deprecation sync, inline commands, verbatim blocks, and unknown command handling; most are `DefaultIgnore` warnings in documentation groups.
- Dependencies/integration: uses `InGroup<Documentation*>` warning groups, `%select` and `%enum_select` formatting, and note/warning pairing for previous locations and suggestions.
- Risks/study notes: heavily UX-oriented; emitter code must provide the right enum discriminants (`CallableKind`, `DeclContainerKind`, `DocCommandKind`) or help text becomes nonsensical. The default-ignore posture means tooling/tests often need explicit warning enabling.
