# Research: sources/llvm-project/clang/lib/AST/CommentLexer.cpp

Source group: `group-004826-9ba74e5a7bb1`
Grouped report: `Docs/researches/groups/group-004826-9ba74e5a7bb1_research.md`

## `sources/llvm-project/clang/lib/AST/CommentLexer.cpp`

Purpose: tokenizes raw comment text into the documentation-comment token stream, including commands, verbatim blocks/lines, HTML tags, HTML character references, text, and synthesized newlines across adjacent comments.

Important symbols/configuration:
- `Lexer::lex` is the top-level state machine over comment boundaries (`LCS_*`) and intra-comment parser modes (`LS_*`).
- `skipTextToken` defines which characters break text and includes special handling for quoted text where commands are ignored.
- Command lexing supports escape sequences, normal commands, typo diagnostics, unknown-command diagnostics, and hardcoded LaTeX `\fX` formulas.
- Verbatim support is split across `setupAndLexVerbatimBlock`, `lexVerbatimBlockFirstLine`, `lexVerbatimBlockBody`, `setupAndLexVerbatimLine`, `lexVerbatimLineText`.
- HTML support includes entity resolution, start/end-tag tokenization, attribute tokens, and stateful cross-line tag lexing.

Dependencies:
- Uses `CommentCommandTraits`, `DiagnosticComment`, generated HTML tag/reference tables, `ConvertUTF`, and `SourceManager`.
- Relies on comment extraction assumptions: consecutive comments separated only by whitespace, valid C comment termination, etc.

Integration role:
- This is the front door for the whole comment parsing pipeline; downstream parser/sema rely on its token kinds and synthesized newlines.
- Also performs early diagnostics for unknown or typo-correctable commands.

Risks:
- State interactions are intricate, especially across comment boundaries while inside HTML-start-tag or verbatim modes.
- Several helpers are intentionally “dumb” or assumption-heavy (`findCCommentEnd`, BCPL newline escaping rules, HTML single-block constraints).
- Invalid HTML/entity syntax often falls back to plain text, which can mask malformed input unless later stages diagnose it.

Study notes:
- Read `lexCommentText` after `lex`; most token-kind behavior is centralized there.
- Separate “comment container” state from “current tokenization sublanguage” state when tracing behavior.
- Generated `.inc` tables are essential for HTML name resolution and tag classification.
