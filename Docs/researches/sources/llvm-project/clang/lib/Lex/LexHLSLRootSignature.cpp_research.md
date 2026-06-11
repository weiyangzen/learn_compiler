# Research: sources/llvm-project/clang/lib/Lex/LexHLSLRootSignature.cpp

Source group: `group-004945-7cf63b13829a`
Grouped report: `Docs/researches/groups/group-004945-7cf63b13829a_research.md`

## `sources/llvm-project/clang/lib/Lex/LexHLSLRootSignature.cpp`
- Purpose: lexer for the HLSL root-signature mini-language.
- Important symbols/configuration: `RootSignatureLexer::lexToken`, `consumeToken`, and `peekNextToken` provide tokenization; punctuators and keywords/enums come from `HLSLRootSignatureTokenKinds.def`; numeric tokens are classified as `int_literal` or `float_literal`, and register tokens recognize `[btsu][0-9...]`.
- Dependencies/integration: relies on `StringRef` slicing, `llvm::StringSwitch`, and generated token-kind definitions. It feeds the HLSL root-signature parser layer, not the general C-family lexer.
- Risks/study notes: numeric scanning is intentionally simple and accepts exponent/sign characters through `isNumberChar`; there is no comment/string handling here; single-character non-punctuator identifiers fall into `invalid` because the code requires `Buffer.size() > 1` before the keyword/register path.
