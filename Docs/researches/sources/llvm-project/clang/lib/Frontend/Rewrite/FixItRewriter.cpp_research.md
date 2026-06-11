# Research: sources/llvm-project/clang/lib/Frontend/Rewrite/FixItRewriter.cpp

Source group: `group-004918-24852780c5bf`
Grouped report: `Docs/researches/groups/group-004918-24852780c5bf_research.md`

## `sources/llvm-project/clang/lib/Frontend/Rewrite/FixItRewriter.cpp`
Purpose: adapt diagnostics so emitted Fix-It hints are accumulated as rewrite edits and optionally written back to files or alternate outputs.

Important symbols: `FixItRewriter` takes over the `DiagnosticsEngine` client in its constructor and restores it in the destructor; `RewritesReceiver` bridges `edit::EditsReceiver` to `Rewriter`; `WriteFixedFile()` emits a single rewritten buffer; `WriteFixedFiles()` applies committed edits and either overwrites files in place or writes alternate filenames returned by `FixItOptions::RewriteFilename`; `HandleDiagnostic()` filters/forwards diagnostics, converts fix-it hints into an `edit::Commit`, validates commitability, commits edits through `edit::EditedSource`, and emits follow-up notes (`note_fixit_applied`, `note_fixit_failed`, etc.); `Diag()` temporarily bypasses itself to emit downstream diagnostics.

Dependencies: built on `DiagnosticsEngine`, `DiagnosticConsumer`, `FixItHint`, `edit::Commit`, `edit::EditedSource`, `Rewriter`, and filesystem output streams. It assumes `FixItOptions` controls policy like `InPlace`, `FixWhatYouCan`, `FixOnlyWarnings`, and `Silent`.

Integration role: this is the reusable engine behind fix-it frontend actions. It sits between semantic diagnostics and rewrite persistence, translating diagnostic hints into concrete textual edits after the compiler has run.

Risks: only committable fix-its are applied, with macro-originated or otherwise noncommittable edits downgraded to notes; the diagnostic client swap is stateful and easy to misuse if nested; `WriteFixedFiles()` silently continues on per-file output errors after reporting them; successful rewrite application is deferred until output time, not immediately flushed to disk.

Study notes: focus on `HandleDiagnostic()` to understand the exact rewrite policy. The distinction between collecting diagnostics, creating an `edit::Commit`, and later materializing them through `Rewriter` is the key design point.
