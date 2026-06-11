# Research: sources/llvm-project/clang/include/clang/Edit/EditedSource.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/Edit/EditedSource.h`
Purpose: holds the accumulated, file-normalized rewrite state after one or more `Commit`s are accepted.

Important symbols/configuration:
- `FileEdit` models one edit slot at a `FileOffset` with inserted `Text` and optional `RemoveLen`.
- `FileEditsTy = std::map<FileOffset, FileEdit>` keeps edits ordered by file and offset.
- Macro handling state lives in `ExpansionToArgMap`, `CurrCommitMacroArgExps`, and `MacroArgUse`, which tracks identifier use through macro argument expansions.
- `IdentTable` plus `StrAlloc` indicate the class interns identifiers/text during rewrite processing.

Dependencies:
- Uses `Commit` as input, `EditsReceiver` as output, and the same Clang source/preprocessor context as `Commit`.
- Depends on `FileOffset` total ordering for stable rewrite sequencing.

Integration role:
- `commit(const Commit&)` is the handoff from validated edit batch to persistent rewrite state.
- `applyRewrites(EditsReceiver&, bool adjustRemovals)` externalizes edits without exposing internal storage.
- `clearRewrites()` resets accumulated state for reuse.

Risks:
- Macro argument deconstruction is stateful across a commit (`startingCommit`/`finishedCommit`), so partial failure or ordering mistakes could corrupt expansion tracking.
- `std::map<FileOffset,...>` implies overlapping edits must be resolved carefully; APIs shown here do not expose conflict policy.
- `adjustRemovals` indicates removal ranges may need post-processing, a likely source of subtle source-location drift.

Study notes:
- This is the durable rewrite engine; compare its `commitInsert*`/`commitRemove` names with similarly named `Commit` methods to separate “validation/staging” from “storage/application”.
- `copyString(const Twine&)` signals edit text is expected to outlive temporary builders.
