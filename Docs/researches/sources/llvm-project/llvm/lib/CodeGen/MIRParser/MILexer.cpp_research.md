# Research: sources/llvm-project/llvm/lib/CodeGen/MIRParser/MILexer.cpp

Source group: `group-006287-6d672c74e40d`
Grouped report: `Docs/researches/groups/group-006287-6d672c74e40d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRParser/MILexer.cpp`
Implements tokenization for MIR machine-instruction text. Core pieces are the internal `Cursor` helper, `MIToken` mutators, and `lexMIToken`, which applies a fixed recognition order over comments/whitespace, block labels, registers, IR references, literals, metadata, punctuation, escaped IR values, and quoted strings.

Important symbols/configuration:
- `skipWhitespace`, `skipComment`, `skipMachineOperandComment` handle MIR-specific trivia.
- `getIdentifierKind` and `getMetadataKeywordKind` hardcode MIR keyword vocabularies, including register flags, CFI ops, memory flags, debug markers, and metadata forms.
- `maybeLex*` helpers encode concrete MIR spellings like `%bb.`, `%stack.`, `%ir.`, `%subreg.`, `@global`, `&extern`, `<mcsymbol ...>`, backtick-quoted IR constants, and hex/float literal forms.
- `unescapeQuotedString` supports `\\` and hex-byte escapes inside quoted strings.

Dependencies are LLVM ADT utilities (`StringRef`, `StringSwitch`, `APSInt`, hex helpers) plus the `MIToken` API from `MILexer.h`. Integration role is strict: parser behavior downstream depends on this token classification and ordering, especially cases where syntax overlaps (`%` registers vs `%bb.`/`%ir.`, identifiers vs keywords, hex integer vs float-like encodings).

Risks/study notes:
- `skipMachineOperandComment` has no EOF guard; an unterminated `/* ...` comment can advance until it finds `*/`, so malformed input handling here is less defensive than most other lexers in the file.
- Keyword tables are duplicated policy: adding new MIR syntax requires updating lexer mappings first or the parser will only see generic identifiers/errors.
- `lexMIToken` recognition order matters; changing it can silently reinterpret valid MIR.
