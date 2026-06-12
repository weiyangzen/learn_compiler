# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/UseRangesCheck.cpp

## Purpose
`UseRangesCheck.cpp` implements a base clang-tidy check for converting iterator-pair algorithm calls into range-based equivalents.

## Important APIs/data structures
- `Indexes` describes begin/end argument positions and which argument is replaced by the range expression.
- `Signature` is a list of begin/end pairs for one overload shape.
- `ReverseIteratorDescriptor` describes reverse adaptor generation and optional header insertion.
- `Replacer` supplies replacement function names, headers, and signatures.
- `Replacers` stores unique replacer objects, while `IncludeInserter` adds required headers.

## Control flow
`registerMatchers()` asks derived checks for replacers, free begin/end names, and reverse descriptors. It builds matchers that pair `begin`/`end` or `rbegin`/`rend` calls on identical side-effect-free expressions, sorting signatures longest first. `check()` identifies the matched replacer and signature, emits a diagnostic, optionally replaces the callee and inserts headers, replaces one iterator argument with the range expression or reverse adaptor expression, then removes the paired iterator arguments and commas.

## Dependencies
The implementation depends on Clang AST matchers, local `Matchers.h` statement identity, lexer source text extraction, `IncludeInserter`, LLVM containers, and language options.

## Integration points
Derived checks implement `getReplacerMap()` and may override diagnostic text, free begin/end methods, and reverse iterator support. Standard library modernization checks can reuse this base to migrate algorithms.

## Risks
The matcher avoids side-effecting range expressions but still performs textual rewrites. `find(nullptr)` is specially skipped for a known range-overload ambiguity. Argument removal must handle commas carefully. Reverse conversions need correct adaptor syntax and header configuration.

## Test/build signals
Tests should cover member and free `begin`/`end`, reverse iterators, side-effect rejection, multiple signatures, function-name replacement, header insertion, comma removal, null pointer `find`, and C++ language-version gating.
