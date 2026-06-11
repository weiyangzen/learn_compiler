# Research: sources/llvm-project/llvm/lib/TableGen/TGLexer.h

Source group: `group-006396-ec7df90b0588`
Grouped report: `Docs/researches/groups/group-006396-ec7df90b0588_research.md`

## `sources/llvm-project/llvm/lib/TableGen/TGLexer.h`
This header declares the lexer API, token enum, and the internal preprocessing state machine.

- Purpose: define the TableGen token set and expose the lexer interface/state queried by the parser.
- Important symbols/configuration:
  - `namespace tgtok::TokKind`: complete token inventory, including punctuation, literals, keywords, object-start markers, and bang operators.
  - Helper predicates `isBangOperator`, `isObjectStart`, `isStringValue` encode parser-facing token categories.
  - `TGLexer` public API: constructor, `Lex()`, dependency access, current token/value accessors, and source locations.
  - Stored token payloads: `CurStrVal` for string-like tokens, `CurIntVal` for numeric tokens, plus `getCurBinaryIntVal()` width calculation.
  - Preprocessor state:
    - `DefinedMacros`
    - `PreprocessorControlDesc`
    - `PrepIncludeStack`
    - helper methods for directive detection, skipping, and error handling
- Dependencies:
  - Depends on LLVM support types (`StringRef`, `StringSet`, `SmallVector`, `SMLoc`, `SMRange`) and `SourceMgr`.
- Integration role:
  - Shared contract between lexer and parser: parser logic depends on stable token ordering/category ranges and payload access rules defined here.
  - The header also documents the preprocessor model and include-stack invariants used by the implementation.
- Risks:
  - Enum range markers (`OBJECT_START_FIRST/LAST`, `BANG_OPERATOR_FIRST/LAST`, `STRING_VALUE_FIRST/LAST`) are structural invariants; adding tokens in the wrong place will silently break category predicates.
  - `getCurIntVal()` only accepts `IntVal`, while binary numbers require `getCurBinaryIntVal()`; callers must distinguish them correctly.
  - Preprocessor comments in the header make clear that cross-file `#ifdef` nesting is forbidden; parser/build expectations must not assume C-preprocessor semantics.
- Study notes:
  - This header is useful as the parser contract reference.
  - When adding syntax, updates usually need to be coordinated across `TokKind`, `LexExclaim()`/keyword handling in `.cpp`, and semantic support in `Record.cpp`.
