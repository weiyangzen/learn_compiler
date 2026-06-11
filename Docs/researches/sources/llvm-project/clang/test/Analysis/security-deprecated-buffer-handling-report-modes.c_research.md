# Research: sources/llvm-project/clang/test/Analysis/security-deprecated-buffer-handling-report-modes.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/security-deprecated-buffer-handling-report-modes.c`
Purpose: checks `security.insecureAPI.DeprecatedOrUnsafeBufferHandling` report gating across `gnu99`/`gnu11`, `ReportMode`, and Annex K macros. Important symbols are the `%{ReportMode}` and `%{EnableAnnexK}` lit substitutions plus `memcpy`, `memset`, and `memmove` calls expected to warn only in selected modes. Integration role is policy/config validation rather than path analysis; study note: it specifically guards “actionable” behavior when Annex K secure replacements are visible.
