# Research: sources/llvm-project/llvm/include/llvm/AsmParser/LLLexer.h

Source group: `group-006164-ff27f231a1ab`
Grouped report: `Docs/researches/groups/group-006164-ff27f231a1ab_research.md`

## `sources/llvm-project/llvm/include/llvm/AsmParser/LLLexer.h`
- Declares the lexer for LLVM textual IR (`.ll`) files, including tokenization state, numeric/string payload storage, diagnostics, and token-position tracking.
- Core state includes current/previous token pointers (`CurPtr`, `TokStart`, `PrevTokEnd`), current token kind/value payloads (`StrVal`, `UIntVal`, `TyVal`, `APFloatVal`, `APSIntVal`), `SourceMgr`, `LLVMContext`, and `IgnoreColonInIdentifiers`.
- Public API:
  - `Lex()` advances and returns `lltok::Kind`.
  - Getters expose token location and typed payloads.
  - `setIgnoreColonInIdentifiers()` switches whether `foo:` lexes as a label token or identifier plus colon.
  - `getTokLineColumnPos()` / `getPrevTokEndLineColumnPos()` provide 0-based positions through `SourceMgr`.
  - `ParseError()` and `Warning()` integrate lexer/parser diagnostics.
- Private surface shows the grammar split: specialized `Lex*` methods for identifiers, numeric forms, sigils (`@`, `%`, `!`, `$`, `^`, `#`), quoted forms, hex/int/float parsing, and comment skipping.
- Integration role: feeds `LLParser` and provides exact token-boundary positions that can back source-location recording such as `AsmParserContext`.
- Risks: error precedence is explicitly managed with `ErrorPriority`; colon handling alters tokenization mode; correctness of hex/FP conversion helpers is critical because token payloads are stored in typed form, not as raw text.
- Study notes: to understand textual IR syntax support, follow `LexToken()` dispatch into the specialized `Lex*` helpers and compare that with the token kinds in `LLToken.h`.
