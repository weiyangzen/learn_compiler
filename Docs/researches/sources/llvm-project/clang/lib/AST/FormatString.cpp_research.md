# Research: sources/llvm-project/clang/lib/AST/FormatString.cpp

Source group: `group-004832-e78fde4d06ff`
Grouped report: `Docs/researches/groups/group-004832-e78fde4d06ff_research.md`

## `sources/llvm-project/clang/lib/AST/FormatString.cpp`
- Purpose: implements shared parsing and type-checking support for `printf`/`scanf`-style format strings.
- Important symbols: parser helpers `ParseAmount`, `ParseNonPositionAmount`, `ParsePositionAmount`, `ParseFieldWidth`, `ParseArgPosition`, `ParseVectorModifier`, `ParseLengthModifier`, `ParseUTF8InvalidSpecifier`; semantic routines on `ArgType`, `OptionalAmount`, `LengthModifier`, `ConversionSpecifier`, and `FormatSpecifier`.
- Parsing/configuration details: behavior is conditioned by `LangOptions` (`OpenCL`, `ObjC`, `FixedPoint`, language mode) and `TargetInfo`/triple checks for platform-specific modifiers like `I32`, `I64`, `w`, GNU `a`, POSIX / FreeBSD / MSVCRT extensions, and Objective-C `%@`.
- Dependencies: depends on `FormatStringParsing.h`, `ASTContext` type queries, `TargetInfo`, UTF-8 helpers, Objective-C pointer types, block pointers, predefined sugar types, and Clang’s canonical/promotion rules.
- Integration role: centralizes the logic used by format-string analysis to parse specifiers, classify expected argument types, compare actual argument types, and validate target/language-specific modifier-specifier combinations.
- Risks: much behavior is extension-heavy and target-sensitive, so small changes can shift diagnostics across platforms; several matching paths intentionally allow promotions or pedantic mismatches; UTF-8 invalid-specifier recovery is narrow and only handles well-formed multibyte sequences.
- Study notes: the highest-value routines are `ArgType::matchesType`, `ArgType::matchesArgType`, and `FormatSpecifier::hasValidLengthModifier`, because they encode most diagnostics policy and ABI-sensitive compatibility rules.
