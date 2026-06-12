# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ReservedIdentifierCheck.cpp

## Purpose
Reports declarations or macros whose identifiers are reserved to the implementation, with an inverse mode for enforcing reserved-style names when desired.

## Important APIs/Data Structures
`ReservedIdentifierCheck` extends `RenamerClangTidyCheck`; it defines `AllowedIdentifiers`, regex parsing, `Invert`, failure classification, replacement generation, and diagnostic metadata. Includes visible here: `ReservedIdentifierCheck.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/Lex/Token.h`, `algorithm`, `cctype`, `optional`. Defined functions/methods include `ReservedIdentifierCheck::parseAllowedIdentifiers`, `ReservedIdentifierCheck::ReservedIdentifierCheck`, `ReservedIdentifierCheck::storeOptions`, `RenamerClangTidyCheck::storeOptions`, `utils::options::serializeStringList`, `std::unique_copy`, `std::string`, `llvm::transformOptional`, `ReservedIdentifierCheck::getDeclFailureInfo`, `ReservedIdentifierCheck::getMacroFailureInfo`, `ReservedIdentifierCheck::getDiagInfo`. Option keys/constants referenced here include `, false)),
      AllowedIdentifiersRaw(utils::options::parseStringList(
          Options.get(`.

## Control Flow
Construction reads options, compiles allow-list regexes, `getDeclFailureInfo()` and `getMacroFailureInfo()` classify names, and `getDiagInfo()` chooses a message/fix for the renamer framework.

## Dependencies
Depends on clang-tidy renamer utilities, option parsing/serialization, `llvm::Regex`, macro tokens, declarations, and language options for C/C++ reserved-name rules. Includes visible here: `ReservedIdentifierCheck.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/Lex/Token.h`, `algorithm`, `cctype`, `optional`. Defined functions/methods include `ReservedIdentifierCheck::parseAllowedIdentifiers`, `ReservedIdentifierCheck::ReservedIdentifierCheck`, `ReservedIdentifierCheck::storeOptions`, `RenamerClangTidyCheck::storeOptions`, `utils::options::serializeStringList`, `std::unique_copy`, `std::string`, `llvm::transformOptional`, `ReservedIdentifierCheck::getDeclFailureInfo`, `ReservedIdentifierCheck::getMacroFailureInfo`, `ReservedIdentifierCheck::getDiagInfo`. Option keys/constants referenced here include `, false)),
      AllowedIdentifiersRaw(utils::options::parseStringList(
          Options.get(`.

## Integration Points
Integrates with the shared renaming check pipeline, so declarations and macros can be diagnosed and fixed consistently with other naming checks.

## Risks
Reserved-name rules are subtle and differ by language context; generated fixups can collide with existing names; invalid allow-list regexes are diagnosed but then ignored.

## Test/Build Signals
Test/build signals include regex option handling, macro and declaration paths, inverse mode, and generated replacement strings; the source notes a TODO for keywords and implementation-defined names.
