# Research: sources/llvm-project/clang/unittests/Format/TestLexer.h

Source group: `group-006122-818c02ff9371`
Grouped report: `Docs/researches/groups/group-006122-818c02ff9371_research.md`

## `sources/llvm-project/clang/unittests/Format/TestLexer.h`
- Purpose: lightweight test utility that turns source snippets into `FormatToken` streams and optionally annotated/unwrapped lines for formatter unit tests.
- Important symbols/config: `TokenList = SmallVector<FormatToken *, 8>`; stream operators for `FormatToken`/`TokenList`; helpers `uneof(...)`, `text(...)`; class `TestLexer`; public methods `lex`, `annotate`, `id`; internal `getNewLexer(...)`.
- Dependencies: private formatter internals `FormatTokenLexer.h`, `TokenAnalyzer.h`, `TokenAnnotator.h`, `UnwrappedLineParser.h`; clang `FileManager`/`SourceManager`; LLVM bump allocator and memory buffers.
- Integration role: shared testing bridge between raw strings and formatter internals. `annotate(...)` runs lexing, unwrapped-line parsing, token annotation, and formatting-information calculation, so higher-level tests can inspect token properties without full formatting passes.
- Risks: utility returns token pointers backed by externally owned allocator/buffer state, so lifetime is tied to test fixture storage; `id(...)` asserts single-token expansion and is only safe for tightly controlled inputs.
- Study notes: this header explains how many formatter tests bypass the full user API and directly exercise lexical/annotation stages; `SourceManagerForFile("test.cpp", "")` and per-call buffer creation keep tests isolated while still using real clang source machinery.
