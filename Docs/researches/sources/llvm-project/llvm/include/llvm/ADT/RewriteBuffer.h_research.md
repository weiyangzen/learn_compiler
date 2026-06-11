# Research: sources/llvm-project/llvm/include/llvm/ADT/RewriteBuffer.h

Source group: `group-006153-510c2219af0a`
Grouped report: `Docs/researches/groups/group-006153-510c2219af0a_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/RewriteBuffer.h`
- Purpose: mutable view of a source buffer used by rewriting machinery, tracking both edited text and source-offset remapping back to the original buffer.
- Key pieces: `DeltaTree Deltas` records insert/delete/replace offset shifts, `RewriteRope Buffer` stores the edited text, and public operations are `Initialize`, `write`, `RemoveText`, `InsertText`, `ReplaceText`; doubled offset keys (`2 * OrigOffset + flag`) distinguish insertion deltas from replacement/deletion deltas.
- Dependencies / role / risks: depends on `DeltaTree`, `RewriteRope`, `StringRef`, `raw_ostream`, and is friended to `clang::Rewriter`; it is the bridge between original source locations and edited output. Risks: implementation bodies are elsewhere, correctness hinges on offset mapping discipline, and the file explicitly warns that writing back over memory-mapped files in place is unsafe.
