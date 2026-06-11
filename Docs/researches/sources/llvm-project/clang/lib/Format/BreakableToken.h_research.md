# Research: sources/llvm-project/clang/lib/Format/BreakableToken.h

Source group: `group-004908-8da2ce91e531`
Grouped report: `Docs/researches/groups/group-004908-8da2ce91e531_research.md`

## `sources/llvm-project/clang/lib/Format/BreakableToken.h`
- Purpose: declares the abstract interface for “breakable” tokens and the concrete token families used by clang-format when it must break/reflow within a token instead of only between tokens.
- Important API: `Split` is the central abstraction `(offset, length)` for removable/replaced whitespace. The base class defines measurement (`getRangeLength`, `getRemainingLength`, `getContentStartColumn`), splitting (`getSplit`, `insertBreak`), compression, reflow hooks, start/end adaptation hooks, and post-break updates.
- Key classes/configuration carriers: `BreakableToken` stores `Tok`, `InPPDirective`, `Encoding`, and `Style`; derived classes specialize for plain string literals, operator-concatenated string literals, generic comments, block comments, and line-comment sections.
- Dependencies: `Encoding.h`, `WhitespaceManager.h`, `llvm/ADT/StringSet.h`, plus forward-declared `FormatStyle`, `FormatToken`, `LineState`. The header is interface-heavy and avoids exposing formatter internals beyond needed types.
- Integration role: this is the contract that allows `ContinuationIndenter` to treat very different token kinds uniformly while preserving token-specific formatting rules.
- Risks/study notes: the abstraction is powerful but subtle. Callers must respect the distinction between logical lines inside one token versus across multiple tokens, and between measurement-only methods and mutation methods that enqueue whitespace replacements.
