# Research: sources/llvm-project/clang/lib/Sema/DeclSpec.cpp

Source group: `group-004961-08c333253c4a`
Grouped report: `Docs/researches/groups/group-004961-08c333253c4a_research.md`

## `sources/llvm-project/clang/lib/Sema/DeclSpec.cpp`
- Purpose: semantic bookkeeping and validation for parsed declaration specifiers, declarators, unqualified ids, and C++ scope specifiers before full declaration construction.
- Important symbols: `UnqualifiedId::set*` stores parsed name variants; `CXXScopeSpec::{Make,Extend,Adopt,...}` maintains `NestedNameSpecifierLoc` plus source ranges; `DeclaratorChunk::getFunction` builds function declarator state including params, exception specs, trailing return types, and copied method qualifiers; `Declarator::{isDeclarationOfFunction,isStaticMember,isExplicitObjectMemberFunction}` classifies parsed declarators; `DeclSpec::Set*` mutators accumulate specifier state; `DeclSpec::Finish` is the central normalization/diagnostic pass.
- Dependencies/configuration: heavily tied to `Sema`, `ASTContext`, `TargetInfo`, `LangOptions`, `SourceManager`, and Clang specifier enums/diagnostics. Behavior is feature-gated for OpenCL, HLSL, C23, pre-C++11 recovery, AltiVec/VSX/ZVector, and constrained auto / pack indexing.
- Integration role: this is a front-end choke point between parser output and later semantic analysis. It converts raw parsed tokens into stable declarator/declspec structures, preserves source locations for diagnostics/fix-its, and enforces language-specific declaration rules before declaration creation.
- Risks/study notes: many paths rely on bitfield/state invariants plus `assert`; `DeclaratorChunk::getFunction` does manual heap/inline storage management and copies exception/param data conditionally; `Finish` mutates invalid combinations into recovery states, so downstream behavior depends on normalization details. Study `Finish`, `SetTypeSpecType` overloads, and `isDeclarationOfFunction` first.
