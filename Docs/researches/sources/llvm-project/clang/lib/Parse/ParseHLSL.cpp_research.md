# Research: sources/llvm-project/clang/lib/Parse/ParseHLSL.cpp

Source group: `group-004953-6e6ceb5f6324`
Grouped report: `Docs/researches/groups/group-004953-6e6ceb5f6324_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseHLSL.cpp`
- Purpose: adds HLSL-specific parser support for `cbuffer`/`tbuffer` declarations and HLSL colon-annotations such as semantics, `register(...)`, and `packoffset(...)`.
- Important symbols: `ParseHLSLBuffer` parses buffer declarations, opens a declaration scope, delegates semantic creation to `Actions.HLSL().ActOnStartBuffer/ActOnFinishBuffer`, and validates contained declarations with `validateDeclsInsideHLSLBuffer`. `ParseHLSLAnnotations` parses colon-based annotations into `ParsedAttributes`, distinguishing resource binding, packoffset, and unparsed semantics. `ParseHLSLSemantic` splits a semantic token into base name plus trailing numeric index. `fixSeparateAttrArgAndNumber` performs a targeted recovery/fix-it when users write split forms like identifier + numeric token.
- Dependencies/configuration: depends on `Parser`, `ParsedAttributes`, `Preprocessor` spelling, `ASTContext` literal construction, and HLSL-specific semantic hooks in `SemaHLSL`. Attribute classification uses `ParsedAttr::getParsedKind(..., AS_HLSLAnnotation)`.
- Integration role: this file is the parser bridge from HLSL surface syntax into Clang’s generic attribute/declaration pipeline. It normalizes HLSL annotations into parser attribute structures so later semantic processing can treat them uniformly.
- Risks: buffer-content validation is intentionally narrow and currently rejects nested `HLSLBufferDecl` and `NamespaceDecl` with a FIXME, so future syntax expansion must update both parser and validator. Annotation parsing assumes specific token shapes; malformed or split tokens rely on recovery helpers and may be brittle if tokenization rules change. `packoffset` parsing performs manual register/component decoding, so semantic mismatches can arise if the accepted grammar evolves.
- Study notes: this file is small but policy-heavy. The key design choice is to lower HLSL syntax into generic `ParsedAttributes` early, rather than introduce separate AST parsing paths everywhere. Semantics parsing preserves explicit trailing indices, which matters for later semantic interpretation.
