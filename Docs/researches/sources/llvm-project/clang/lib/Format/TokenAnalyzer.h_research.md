# Research: sources/llvm-project/clang/lib/Format/TokenAnalyzer.h

Source group: `group-004911-3b0fdb65c178`
Grouped report: `Docs/researches/groups/group-004911-3b0fdb65c178_research.md`

## `sources/llvm-project/clang/lib/Format/TokenAnalyzer.h`
- Purpose: declares the generic analyzer framework and the `Environment` wrapper around source text plus affected ranges.
- Important symbols:
  - `Environment`: stores the source manager/file identity, converted char ranges, and fragment indentation metadata (`FirstStartColumn`, `NextStartColumn`, `LastStartColumn`).
  - `Environment::make`: safe factory for virtual-file environments.
  - `TokenAnalyzer`: abstract `UnwrappedLineConsumer` with public `process()` and protected pure-virtual `analyze(...)`.
  - Shared protected state includes `Style`, `LangOpts`, `Env`, `AffectedRangeMgr`, `UnwrappedLines`, and `Encoding`.
- Dependencies:
  - Includes `AffectedRangeManager.h`, `FormatTokenLexer.h`, and `TokenAnnotator.h`; subclasses therefore operate within the formatter token pipeline.
- Integration role: base class used by specialized passes to consume parser output without reimplementing lexing, file setup, or affected-range handling.
- Risks:
  - The interface exposes a fairly coupled internal pipeline, so subclasses are expected to understand annotated token structure and run segmentation.
  - `Environment` has dual ownership/reference behavior for `SourceManager`, which is efficient but easy to misuse if expanded.
- Study notes:
  - This header defines the framework boundary: subclasses override only `analyze`, while `process` in the `.cpp` handles the rest.
  - The start-column fields matter for formatting fragments rather than full files; that is a recurring concern in clang-format internals.
