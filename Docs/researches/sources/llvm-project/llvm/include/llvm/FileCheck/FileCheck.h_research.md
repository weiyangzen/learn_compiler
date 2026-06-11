# Research: sources/llvm-project/llvm/include/llvm/FileCheck/FileCheck.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/FileCheck/FileCheck.h`
- Purpose: public C++ API for using FileCheck as a library, including configuration, parsing, matching, and diagnostic capture.
- Configuration: `FileCheckRequest` captures prefix lists, whitespace/case behavior, implicit negatives, variable scoping, DAG overlap compatibility, and verbosity flags.
- Directive typing: `Check::FileCheckKind`, `FileCheckKindModifier`, and `FileCheckType` represent parsed directive kinds plus count and literal-match modifier.
- Diagnostic model: abstract `FileCheckDiag` hierarchy splits match-result diagnostics (`MatchFoundDiag`, `MatchNoneDiag`) from follow-up notes (`MatchFuzzyDiag`, `MatchCustomNoteDiag`); `FileCheckDiagList` associates note diagnostics with the most recent match result.
- Main engine: `FileCheck` owns request state, pattern context, and parsed `CheckStrings`; public entry points are `readCheckFile`, `ValidateCheckPrefixes`, `CanonicalizeFile`, and `checkInput`.
- Dependencies: regex, source locations (`SMLoc`, `SMRange`), memory buffers, source manager, LLVM casting support.
- Integration role: this header exposes both end-user matching behavior and structured diagnostics suitable for IDE/testing tooling instead of just stderr text.
- Risks/study notes: some diagnostics distinguish “not successful” from “error” (`Discarded` vs true failure); `FileCheckDiagList::adjustPrevMatchFoundDiag` assumes the last match result is a `MatchFoundDiag`, so caller sequencing matters.
