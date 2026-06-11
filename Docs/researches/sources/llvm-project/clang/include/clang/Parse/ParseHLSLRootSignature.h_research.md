# Research: sources/llvm-project/clang/include/clang/Parse/ParseHLSLRootSignature.h

Source group: `group-004807-2c1428859d87`
Grouped report: `Docs/researches/groups/group-004807-2c1428859d87_research.md`

## `sources/llvm-project/clang/include/clang/Parse/ParseHLSLRootSignature.h`

Purpose: declares the parser for HLSL root signature strings, converting tokenized root-signature syntax into LLVM/DirectX root-signature data structures and diagnostics.

Important symbols:
- `class RootSignatureParser`
- Constructor:
  - `RootSignatureParser(llvm::dxbc::RootSignatureVersion Version, StringLiteral *Signature, Preprocessor &PP);`
- Main API:
  - `bool parse();`
  - `ArrayRef<RootSignatureElement> getElements();`
- Root element parse methods:
  - `parseRootFlags`, `parseRootConstants`, `parseRootDescriptor`, `parseDescriptorTable`, `parseDescriptorTableClause`, `parseStaticSampler`
- Parameter-state structs used to enforce “any order, only once” parsing:
  - `ParsedConstantParams`
  - `ParsedRootDescriptorParams`
  - `ParsedClauseParams`
  - `ParsedStaticSamplerParams`
- Common/token helpers:
  - `consumeExpectedToken`, `tryConsumeExpectedToken`, `skipUntilExpectedToken`, `skipUntilClosedParens`, `getTokenLocation`, `reportDiag`
- Numeric conversion helpers:
  - `handleUIntLiteral`, `handleIntLiteral`, `handleFloatLiteral`, `verifyZeroFlag`
- External entry points:
  - `IdentifierInfo *ParseHLSLRootSignature(...)`
  - `void HandleRootSignatureTarget(...)`

Dependencies:
- Clang AST/lexer/sema infrastructure:
  - `clang/AST/Expr.h`
  - `clang/Basic/DiagnosticParse.h`
  - `clang/Lex/LexHLSLRootSignature.h`
  - `clang/Lex/Preprocessor.h`
  - `clang/Sema/SemaHLSL.h`
- LLVM ADTs:
  - `SmallVector`, `StringRef`
- LLVM HLSL/DXBC schema types:
  - `llvm/Frontend/HLSL/HLSLRootSignature.h`

Integration role:
- Sits between HLSL lexical analysis (`RootSignatureLexer`) and sema/front-end handling.
- Produces in-memory `RootSignatureElement` objects tied to a `RootSignatureVersion`.
- Uses `Preprocessor` diagnostics and source locations, so parse errors are surfaced through standard Clang reporting rather than ad hoc mechanisms.
- `ParseHLSLRootSignature` and `HandleRootSignatureTarget` look like front-door hooks for sema or attribute processing.

Risks:
- Parser contracts are largely comment-based: callers must ensure `CurToken` is positioned correctly before invoking specific parse methods.
- Extensive use of `std::optional` for error signaling makes propagation discipline important; dropping a `nullopt` would silently corrupt parse state.
- `CurToken` and token-skipping recovery routines imply nontrivial error-recovery behavior; malformed input could expose corner cases around synchronization.
- `Signature` is a `StringLiteral *`, so multi-token literal handling and location mapping are subtle enough to require a dedicated `getTokenLocation`.
- Numeric parsing intentionally matches DXC behavior; any divergence in literal edge cases would be ABI/toolchain relevant for HLSL compatibility.

Study notes:
- The comments are unusually valuable here: they define the parser’s internal calling convention and recovery model.
- This header suggests a hand-written recursive-descent parser over a specialized token stream.
- For deeper study, follow `RootSignatureToken::Kind`, `RootSignatureLexer`, and LLVM’s root-signature type definitions to see how syntax maps into DXBC/HLSL semantic structures.
