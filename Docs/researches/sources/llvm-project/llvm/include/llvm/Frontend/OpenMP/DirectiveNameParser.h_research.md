# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/DirectiveNameParser.h

Source group: `group-006195-1e63deff8a40`
Grouped report: `Docs/researches/groups/group-006195-1e63deff8a40_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/DirectiveNameParser.h`
- Purpose: incremental parser for OpenMP directive names based on the directive spellings generated from OpenMP metadata.
- Important symbols:
  - `DirectiveNameParser::State` is a trie node with `Value` and token transitions.
  - `initial()` returns the root state; `consume()` advances one token and tolerates `nullptr` current state.
  - `tokenize(StringRef)` splits a directive spelling into tokens for parser construction/use.
- Dependencies:
  - Uses `OMP.h` for `Directive` enum values.
  - Uses `StringMap<State>` as trie edges and `SmallVector<StringRef>` for token output.
- Integration role:
  - Lets callers parse directive names token-by-token rather than matching raw full strings.
  - Explicitly limited to names listed in generated OpenMP metadata; not a general Fortran end-directive recognizer unless listed.
- Risks:
  - `State::isValid()` assumes `Transition` exists; implementation must initialize it consistently.
  - Tokenization policy defines parse behavior; any mismatch with source-language lexing will surface here.
  - Since validity is metadata-driven, new spellings must land in `OMP.td`/generated data before the parser can accept them.
- Study notes:
  - Conceptually this is a static trie over directive spellings.
  - The constructor’s `SourceLanguage` parameter implies language-filtered insertion of names.
