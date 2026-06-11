# Research: sources/llvm-project/clang/lib/AST/CommentCommandTraits.cpp

Source group: `group-004826-9ba74e5a7bb1`
Grouped report: `Docs/researches/groups/group-004826-9ba74e5a7bb1_research.md`

## `sources/llvm-project/clang/lib/AST/CommentCommandTraits.cpp`

Purpose: defines lookup, registration, typo correction, and ID management for documentation command metadata.

Important symbols/configuration:
- Builtin command table comes from `CommentCommandInfo.inc`.
- `CommandTraits::registerCommentOptions` registers user-configured block commands from `CommentOptions`.
- `getCommandInfoOrNULL` / `getCommandInfo` unify builtin and dynamically registered commands.
- `getTypoCorrectCommandInfo` performs edit-distance-1 correction, excluding one-character impostors.
- `createCommandInfoWithName` allocates custom `CommandInfo` objects in a bump allocator and assigns compact IDs.

Dependencies:
- Depends on `CommentOptions`, generated command metadata, and `llvm::BumpPtrAllocator`.
- ID capacity is constrained by `CommandInfo::NumCommandIDBits`.

Integration role:
- Shared command metadata service for lexer, brief parser, parser, and semantic analysis.
- Dynamic registration supports unknown commands and user-provided block commands without touching builtin tables.

Risks:
- Registered-command lookup is linear by name and by ID offset into `RegisteredCommands`.
- ID-space overflow is guarded only by an `assert`.
- Typo correction returns a result only on a unique best match, so ambiguous near-matches intentionally fall through.

Study notes:
- Distinguish builtin commands from registered commands; many downstream behaviors depend on flags embedded in `CommandInfo`.
- The allocator-backed lifetime means command descriptors are effectively parser-context singletons.
