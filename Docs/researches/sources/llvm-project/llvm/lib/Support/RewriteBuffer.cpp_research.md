# Research: sources/llvm-project/llvm/lib/Support/RewriteBuffer.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/RewriteBuffer.cpp`
- Implements `RewriteBuffer` mutation primitives over an internal rope-backed buffer: `write`, `RemoveText`, `InsertText`, and `ReplaceText`.
- Depends on `RewriteRope` iteration and offset-mapping helpers from the header (`getMappedOffset`, `AddReplaceDelta`, `AddInsertDelta`); `write` emits whole rope pieces efficiently instead of iterating character-by-character.
- Risks/study notes: `removeLineIfEmpty` contains a documented offset-accounting bug when prior edits exist on the same line; line cleanup only removes whitespace excluding newline and relies on debug-only bounds assertions.
