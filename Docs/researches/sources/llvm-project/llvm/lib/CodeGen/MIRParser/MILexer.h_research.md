# Research: sources/llvm-project/llvm/lib/CodeGen/MIRParser/MILexer.h

Source group: `group-006287-6d672c74e40d`
Grouped report: `Docs/researches/groups/group-006287-6d672c74e40d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRParser/MILexer.h`
Declares the MIR token model and the `lexMIToken` entry point. `MIToken::TokenKind` is the shared ABI between lexer and parser, covering punctuation, MIR keywords, metadata keywords, register/global/block reference forms, literals, and special operand encodings.

Important API surface:
- `MIToken` stores `Kind`, source `Range`, optional `StringValue`, owned string storage for unescaped text, and `APSInt` integer payloads.
- Convenience predicates (`isRegister`, `isRegisterFlag`, `isMemoryOperandFlag`, `isNewlineOrEOF`, `hasIntegerValue`) encode parser-facing token classes.
- `lexMIToken(StringRef, MIToken&, function_ref<...>)` consumes one token and returns the remaining source slice.

Dependencies are intentionally light: `APSInt`, `StringRef`, `Twine`, and `function_ref` conventions from LLVM. Integration role is foundational: `MIParser.cpp` relies on these token categories instead of re-decoding syntax.

Risks/study notes:
- Token kinds are extensive and tightly coupled to parser switches; adding/removing enum members requires coordinated updates in lexer, parser, and likely printer/tests.
- `hasIntegerValue()` defines which token kinds participate in generic integer extraction; forgetting a new numeric token there would create subtle parse failures rather than type errors.
