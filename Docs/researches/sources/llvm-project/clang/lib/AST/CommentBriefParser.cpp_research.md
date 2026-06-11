# Research: sources/llvm-project/clang/lib/AST/CommentBriefParser.cpp

Source group: `group-004826-9ba74e5a7bb1`
Grouped report: `Docs/researches/groups/group-004826-9ba74e5a7bb1_research.md`

## `sources/llvm-project/clang/lib/AST/CommentBriefParser.cpp`

Purpose: extracts a brief description string from tokenized comments by scanning the first paragraph, explicit brief commands, and returns commands.

Important symbols/configuration:
- `cleanupBrief` compresses whitespace, trims ends, and normalizes newlines to spaces.
- `BriefParser::Parse` tracks `InFirstParagraph`, `InBrief`, and `InReturns` to choose which text to accumulate.
- `Traits.getCommandInfo` drives recognition of brief, returns, and block commands.

Dependencies:
- Consumes tokens from `CommentLexer` and command metadata from `CommentCommandTraits`.
- Uses `clang::isWhitespace` and LLVM string helpers.

Integration role:
- Produces the short summary text likely used by higher-level comment consumers without constructing the full comment AST.
- Honors explicit Doxygen-style `\brief` and `\returns` semantics over raw first-paragraph text.

Risks:
- Behavior is deliberately simple; unsupported token kinds are dropped.
- Paragraph boundary handling depends on lexer newline/tokenization conventions.
- If both brief and returns text exist, brief wins, otherwise returns text is used as fallback.

Study notes:
- This is intentionally not a full parser; it is a lightweight summary extractor.
- The state machine is small enough to reason about directly from `Parse`.
