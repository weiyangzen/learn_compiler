# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/MisleadingBidirectionalCheck.cpp

## Purpose
Implements detection of unterminated or misleading bidirectional Unicode control sequences in comments and string literals.

## Important APIs/Data Structures
`containsMisleadingBidi` scans UTF-8 text and tracks a stack of expected bidi terminators (`PDF` or `PDI`). `MisleadingBidirectionalHandler` derives from `CommentHandler` to inspect comments. String literal scanning is done through an AST matcher.

## Control Flow
The scanner advances over ASCII and UTF-8 code points, clears contexts on line or paragraph separators when appropriate, pushes control contexts for RLO/RLE/LRO/LRE/RLI/LRI/FSI, and pops on PDF/PDI. `registerPPCallbacks` installs the comment handler. `registerMatchers` matches all string literals. `check` warns on string literals whose bytes leave an open bidi context.

## Dependencies
Uses Clang `Preprocessor`, `CommentHandler`, `Lexer`, string literal AST nodes, and LLVM UTF conversion.

## Integration Points
Registered as `misc-misleading-bidirectional`. It combines PP comment handling with AST matching, so it can inspect source text not represented by AST nodes.

## Risks
Invalid UTF-8 is skipped byte-by-byte. The comment handler has a FIXME about distinguishing block comments, and line-break handling differs between comments and string literals.

## Test/Build Signals
Tests should cover comments, string literals, balanced and unbalanced bidi controls, line breaks, invalid UTF-8, and PP callback registration.
