# Research: sources/llvm-project/llvm/lib/MC/MCParser/AsmParser.cpp

Source group: `group-006359-aa2ad153e662`
Grouped report: `Docs/researches/groups/group-006359-aa2ad153e662_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/AsmParser.cpp`

Core generic assembler parser for LLVM MC. `AsmParser` derives from `MCAsmParser` and owns statement parsing, expression parsing, directive dispatch, macro expansion, conditional assembly state, include/incbin handling, DWARF/CodeView/CFI directive parsing, MS inline asm rewriting, and final validation/finalization. `HLASMAsmParser` is a z/OS SystemZ specialization that changes token-space handling and statement interpretation.

Important symbols and configuration:
- `AsmParser::Run()` is the top-level driver: initializes sections, primes the lexer, loops `parseStatement`, emits delayed diagnostics, validates unmatched conditionals and undefined locals, and finalizes `MCStreamer`.
- `DirectiveKind` plus `DirectiveKindMap` is the central generic directive registry. It covers data emission, section-independent directives, debug info, CFI, macros, conditionals, LTO discard, pseudo probes, and more.
- `ParseStatementInfo` carries parsed operands/opcode/rewrite state across statement parsing and target matching.
- Macro system state is split across `MacroInstantiation`, `ActiveMacros`, `MacroLikeBodies`, `MacrosEnabledFlag`, `AltMacroMode`, and `NumOfMacroInstantiations`.
- Expression parsing is precedence-based: `parsePrimaryExpr`, `parseExpression`, `parseBinOpRHS`, `getBinOpPrecedence`, with Darwin/GNU precedence variants.
- Debug/source mapping uses `CppHashInfoTy`, `enabledGenDwarfForAssembly()`, `.file/.loc` parsing, and `DiagHandler` to remap diagnostics after `# line "file"` comments.
- MS inline asm support depends on `AsmRewrite` generation in `parseMSInlineAsm`, later sorted by `rewritesSort`.

Dependencies and integration:
- Heavily coupled to `MCContext`, `MCStreamer`, `AsmLexer`, `MCTargetAsmParser`, `MCExpr` hierarchy, `MCSection`, `MCSymbol`, DWARF/CodeView helpers, and platform parser extensions created by `createCOFFAsmParser`, `createELFAsmParser`, `createDarwinAsmParser`, etc.
- `parseStatement` sequences parsing responsibility as: target parser directives, extension directives, then generic directives; normal instructions are parsed/matched through target hooks `parseInstruction` and `matchAndEmitInstruction`.
- Object-format specialization is injected in the constructor via `PlatformParser`; optional LFI rewriting is injected through `createLFIAsmParser`.

Risks and edge cases visible here:
- Extremely stateful control flow: macro nesting, include stacks, conditional stacks, and current buffer jumps interact through `CurBuffer`, `ActiveMacros`, and `TheCondStack`; bugs here are likely hard to diagnose.
- Macro expansion is lexical/textual, not AST-based; behavior depends on target/dialect (`IsDarwin`, `AltMacroMode`, `%expr`, angle-bracket strings, positional/named args).
- Directive surface is very large and centralized, so additions can easily miss validation/finalization paths or dialect-specific constraints.
- `parseDirectiveCVDefRange()` appears to return `true` even after successful emission in all switch arms, which reads like a likely bug or success/error inversion hazard.
- Diagnostics are sensitive to `CppHashInfo` buffer matching and macro instantiation context; wrong buffer transitions could misattribute errors.
- `.lto_discard` intentionally clears and rebuilds discard state, so its effect is per-directive occurrence, not cumulative across file lifetime.

Study notes:
- Start with `Run()`, `parseStatement()`, and `parseAndMatchAndEmitTargetInstruction()` to understand the parser pipeline.
- Then read expression parsing and macro code paths; they explain most nontrivial lexer/parser state transitions.
- Treat the directive handlers as clusters: data emission, debug info, CFI, macros, conditionals, MS inline asm.
- `HLASMAsmParser` is small but important: it shows how alternate statement grammars layer on the same generic backend.
