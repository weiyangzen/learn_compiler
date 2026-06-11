# Research: sources/llvm-project/clang/unittests/Parse/ParseHLSLRootSignatureTest.cpp

Source group: `group-006125-0a09cce09b5c`
Grouped report: `Docs/researches/groups/group-006125-0a09cce09b5c_research.md`

## `sources/llvm-project/clang/unittests/Parse/ParseHLSLRootSignatureTest.cpp`
- Purpose: exhaustive parser/lexer regression suite for HLSL root-signature parsing.
- Important symbols: `ExpectedDiagConsumer` tracks a single expected diagnostic; fixture builds minimal `Preprocessor`, `ASTContext`, and `StringLiteral` wrapper; tested class is `hlsl::RootSignatureParser`.
- Key coverage: valid parsing of descriptor tables, static samplers, sampler/root flags, root constants, root descriptors, numeric literal forms, trailing commas, and root-signature version-dependent defaults (`V1_0` vs `V1_1`); invalid parsing checks expected `diag::err_*` codes for syntax, missing/repeated params, invalid enums, overflow/underflow, and duplicate root flags.
- Dependencies: `LexHLSLRootSignature`, `ParseHLSLRootSignature`, DXBC/HLSL enums (`llvm::dxbc`, `llvm::hlsl::rootsig`), diagnostics, AST string-literal support.
- Integration role: directly guards the HLSL root-signature mini-language frontend and its mapping into DXBC-compatible semantic structures.
- Risks/study notes: tests assert concrete defaults/enum combinations, so ABI-like semantic changes are tightly constrained; `ExpectedDiagConsumer` only validates the first diagnostic, so multi-error behavior is intentionally not covered here.
