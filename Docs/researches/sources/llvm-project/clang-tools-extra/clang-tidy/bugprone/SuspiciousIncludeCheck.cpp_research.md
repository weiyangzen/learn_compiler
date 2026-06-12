# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousIncludeCheck.cpp

## Purpose
Warns when an implementation file appears to include another implementation file, such as `.cpp`-like files, instead of a header.

## Important APIs/Data Structures
`SuspiciousIncludeCheck` derives from `ClangTidyCheck`, stores `IgnoredRegexString` and compiled `llvm::Regex`, and implements preprocessor include callbacks rather than AST matchers. Includes visible here: `SuspiciousIncludeCheck.h`, `../utils/FileExtensionsUtils.h`, `clang/AST/ASTContext.h`, `clang/Lex/Preprocessor.h`, `optional`. Defined functions/methods include `SuspiciousIncludeCheck::SuspiciousIncludeCheck`, `SuspiciousIncludeCheck::registerPPCallbacks`, `SuspiciousIncludeCheck::storeOptions`, `SuspiciousIncludePPCallbacks::InclusionDirective`, `llvm::sys::path::replace_extension`. Declared classes include `SuspiciousIncludePPCallbacks`. Option keys/constants referenced here include `).value_or(`. Diagnostic fragments include: `suspicious #%0 of file with '%1' extension`; `did you mean to include '%0'?`.

## Control Flow
The check registers PP callbacks, filters include file names through the ignore regex, classifies source/header extensions, and diagnoses suspicious implementation-file includes.

## Dependencies
Depends on clang-tidy check infrastructure, preprocessor/source manager callbacks, option storage, and `llvm::Regex`. Includes visible here: `SuspiciousIncludeCheck.h`, `../utils/FileExtensionsUtils.h`, `clang/AST/ASTContext.h`, `clang/Lex/Preprocessor.h`, `optional`. Defined functions/methods include `SuspiciousIncludeCheck::SuspiciousIncludeCheck`, `SuspiciousIncludeCheck::registerPPCallbacks`, `SuspiciousIncludeCheck::storeOptions`, `SuspiciousIncludePPCallbacks::InclusionDirective`, `llvm::sys::path::replace_extension`. Declared classes include `SuspiciousIncludePPCallbacks`. Option keys/constants referenced here include `).value_or(`. Diagnostic fragments include: `suspicious #%0 of file with '%1' extension`; `did you mean to include '%0'?`.

## Integration Points
Runs during preprocessing as part of clang-tidy and is configured by an ignore regex option.

## Risks
Extension-based classification is project-dependent; generated or amalgamated builds may intentionally include implementation files; regex mistakes can hide diagnostics.

## Test/Build Signals
Signals include option serialization, regex validity, include callback registration, and diagnostics for source-like file extensions.
