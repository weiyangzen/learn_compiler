# Research: sources/llvm-project/clang/include/clang/AST/CommentCommandTraits.h

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/CommentCommandTraits.h`
- Purpose: defines metadata for documentation commands and the registry/lookup API used during lexing and parsing.
- Important symbols: `CommandInfo` bitfield flags (`IsInlineCommand`, `IsParamCommand`, `IsVerbatimBlockCommand`, etc.), `NumCommandIDBits = 20`, `CommandTraits::KnownCommandIDs`, lookup APIs, and registration APIs for unknown/custom block commands.
- Dependencies: `CommentOptions`, LLVM allocator/container utilities, and generated command lists from `CommentCommandList.inc`.
- Integration role: shared classification layer for lexer tokenization, parser behavior, semantic checks, typo correction, and alias handling.
- Risks: field order/layout is tablegen-coupled; ID space is size-limited; `getCommandInfo()` assumes success and calls `llvm_unreachable`; dynamically registered commands must remain allocator-backed for stable storage.
- Study notes: builtin command metadata is separate from runtime-registered commands; `registerCommentOptions` is the extension hook for user-configured commands.
