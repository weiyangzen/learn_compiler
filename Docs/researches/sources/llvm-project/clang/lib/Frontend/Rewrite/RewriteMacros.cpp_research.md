# Research: sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteMacros.cpp

Source group: `group-004918-24852780c5bf`
Grouped report: `Docs/researches/groups/group-004918-24852780c5bf_research.md`

## `sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteMacros.cpp`
Purpose: implement `-rewrite-macros` by comparing raw lexed main-file tokens with preprocessed tokens and inserting/commenting text to expose macro expansions while keeping original source structure, comments, and includes.

Important symbols: `isSameToken()` relaxes equality to treat raw identifiers and keywords with the same `IdentifierInfo` as equivalent; `GetNextRawTok()` advances through raw-token vectors with optional comment skipping; `LexRawTokensFromMainFile()` raw-lexes the main file with comment retention; `RewriteMacrosInInput()` drives the parallel walk of raw tokens and preprocessed tokens, using a `Rewriter` buffer on the main file.

Dependencies: uses `Preprocessor`, raw `Lexer`, `SourceManager`, `Rewriter`, and rewrite buffers. It only rewrites the main file and ignores preprocessed tokens whose expansion location is outside the main file.

Integration role: the algorithm treats mismatches between raw and preprocessed streams as evidence of macro deletion or expansion. Deleted raw runs are commented out in place; extra preprocessed tokens are inserted before the corresponding raw offset. Preprocessor directives are preserved, with `#warning` and `#pragma mark` commented out specially.

Risks: this is heuristic textual reconstruction, not an AST-aware transform; it assumes token offset alignment in the main file and may be brittle around complex macro interactions, empty expansions, directive boundaries, and comments; only main-file expansions are considered, so header-originated expansions are intentionally ignored.

Study notes: the key mental model is “diff raw lexing against PP output by file offset.” `RewriteMacrosInInput()` is short enough to read end-to-end and shows how Clang sometimes builds source-to-source transformations from token stream correlation rather than semantic rewrites.
