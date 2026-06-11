# Research: sources/llvm-project/clang/unittests/AST/DeclPrinterTest.cpp

Source group: `group-006106-8eb2ac0a0f3c`
Grouped report: `Docs/researches/groups/group-006106-8eb2ac0a0f3c_research.md`

## `sources/llvm-project/clang/unittests/AST/DeclPrinterTest.cpp`
- Purpose: regression suite for `Decl::print()` and related pretty-printing across C, C++, and ObjC; comments explicitly mark known bad-but-pinned output with “Should be” / “WRONG”.
- Important symbols: `PrintDecl()` builds a `PrintingPolicy` with `TerseOutput=true`, `Indentation=0`, and `PrintInstantiation=false`; `PrintedDeclMatches()` wraps `PrintedNodeMatches<Decl>` and filters implicit decls.
- Dependencies/config: uses `ASTPrint.h`, AST matchers, `tooling::runToolOnCodeWithArgs`, and per-language wrappers (`CXX98`, `CXX11`, `CXX17`, `C11`, ObjC), plus flags like `-fno-delayed-template-parsing`.
- Integration/risk/study notes: broad coverage of policy knobs (`FullyQualifiedName`, `SuppressTagKeyword`, `SuppressScope`, `ConstantsAsWritten`, `CleanUglifiedParameters`, `PolishForDeclaration`, `SuppressDeclAttributes`); many assertions intentionally lock in current printer quirks such as omitted semicolons or simplified bodies.
