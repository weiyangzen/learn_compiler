# Research: sources/llvm-project/clang/include/clang/Edit/Commit.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/Edit/Commit.h`
Purpose: declares `clang::edit::Commit`, a staging object for source edits before they are applied to an `EditedSource` or emitted directly from source manager state.

Important symbols/configuration:
- `EditKind` distinguishes `Act_Insert`, `Act_InsertFromRange`, and `Act_Remove`.
- `Edit` stores both source-facing locations (`OrigLoc`) and normalized file offsets (`Offset`, `InsertFromRangeOffs`, `Length`), plus insertion ordering via `BeforePrev`.
- Constructors support either a live `EditedSource &` sink or standalone validation against `SourceManager`/`LangOptions`/`PPConditionalDirectiveRecord`.
- `IsCommitable` gates whether queued edits are valid; `CachedEdits` preserves edit order.

Dependencies:
- Relies on Clang source abstractions (`SourceLocation`, `CharSourceRange`, `SourceManager`, `LangOptions`) and edit-local `FileOffset`.
- `PPConditionalDirectiveRecord` suggests edit validation is preprocessor-aware.
- Uses `llvm::BumpPtrAllocator` to own copied insertion text.

Integration role:
- Public helpers (`insert*`, `remove`, `replace*`, `insertWrap`) normalize higher-level refactor operations into cached primitive edits.
- Private `can*` methods separate edit legality checks from `add*`/`commit*` mutation.

Risks:
- Macro-boundary editing is delicate; dedicated `isAtStartOfMacroExpansion`/`isAtEndOfMacroExpansion` shows expansion handling is a core hazard.
- Multiple insertions at same offset depend on `beforePreviousInsertions`; ordering bugs would change emitted text.
- Standalone commits versus commits attached to `EditedSource` imply two execution paths to keep behaviorally aligned.

Study notes:
- Read this with `EditedSource.h`; `Commit` is the validation/planning layer, not the rewrite store.
- The overload set makes token-range vs char-range semantics explicit, which matters for off-by-one/token-end behavior.
