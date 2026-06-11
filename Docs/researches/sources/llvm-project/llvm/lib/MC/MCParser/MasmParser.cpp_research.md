# Research: sources/llvm-project/llvm/lib/MC/MCParser/MasmParser.cpp

Source group: `group-006361-ac14457673cb`
Grouped report: `Docs/researches/groups/group-006361-ac14457673cb_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/MasmParser.cpp`
- Purpose: concrete MASM-flavored `MCAsmParser` for `llvm-ml`, covering token lexing, MASM expression parsing, text/integer macro expansion, conditional assembly, `STRUCT`/`UNION` layout and initialization, data directives, include handling, and MS inline-asm rewriting.
- Important symbols:
  - `MasmParser`: owns lexer state, directive/builtin maps, macro stacks, conditional state, struct/type tables, and inline-asm rewrite collection.
  - `MacroInstantiation`, `ParseStatementInfo`: track nested macro execution and per-statement parse/match state.
  - `StructInfo`, `FieldInfo`, `FieldInitializer`: internal model for MASM aggregate types and default/explicit initializers.
  - `Variable`: MASM variables/text macros with redefinition policy.
  - `DirectiveKindMap`, `BuiltinSymbolMap`, `BuiltinFunctionMap`: central dispatch for MASM directives and built-ins like `@date`, `@time`, `@line`, `@catstr`.
- Dependencies/integration:
  - Sits directly on LLVM MC abstractions: `MCAsmParser`, `AsmLexer`, `MCExpr`, `MCStreamer`, `MCContext`, `MCTargetAsmParser`, `MCSymbolCOFF`, `MCAsmParserExtension`.
  - Constructor hard-selects a platform parser via `createCOFFMasmParser()` and fatally rejects non-COFF object formats, so this implementation is explicitly COFF-oriented.
  - `parseStatement` is the main integration point: it arbitrates between extension directives, target directives, generic MASM directives, macros, user-defined types, and target instruction parsing/matching.
  - `parseMSInlineAsm` converts parsed MASM inline asm into rewritten GNU-style asm plus operand/clobber metadata for frontend consumption.
- Notable behavior/configuration:
  - Default assembler dialect is Intel (`AssemblerDialect = 1U`), unless overridden.
  - `setParsingMSInlineAsm` flips lexer integer rules to MASM-compatible binary/hex forms.
  - `checkForValidSection` auto-initializes sections for ordinary assembly but not in MS inline asm mode.
  - `STRUCT` handling preserves alignment/offset rules, supports nested anonymous substructures, `ORG`, `ALIGN`, `EVEN`, and typed field lookup via `KnownType`/`Structs`.
- Risks visible in this snippet:
  - `FieldInitializer` manually manages a tagged union; both assignment operators destroy the old member when types differ but then assign into the new arm without placement-constructing it first. That is undefined-behavior territory.
  - Move constructor/assignment copy payloads instead of moving them, which is safe only if the union state handling is otherwise correct and is inefficient regardless.
  - `parseScalarInstList` calls `parseScalarInitializer` but ignores its boolean result, so parse failures can be silently dropped.
  - `emitIntegralValues` calls `emitIntValue` in a loop and ignores its return value, so emission errors may be lost.
  - `parseStructInitializer` appears to increment `AngleBracketDepth` twice for `<...>` initializers: once in `parseOptionalAngleBracketOpen()` and again locally, which can desynchronize expression termination around `>`.
- Study notes:
  - The file mixes lexical macro expansion and parser-driven directive handling; tracing `Lex()`, `expandMacros()`, `handleMacroEntry/Exit`, and `parseStatement()` is the fastest way to understand control flow.
  - Type/member lookup is split between textual symbol handling (`parsePrimaryExpr`) and struct metadata helpers (`lookUpField`, `lookUpType`); field references can collapse to offsets or propagate type info.
  - MASM “text items” are their own sub-language (`parseTextItem`) and are reused across `textequ`, conditional directives, macro exits, and built-in macro functions.
