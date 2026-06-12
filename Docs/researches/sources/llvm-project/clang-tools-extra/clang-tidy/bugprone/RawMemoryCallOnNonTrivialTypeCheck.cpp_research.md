# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/RawMemoryCallOnNonTrivialTypeCheck.cpp

## Purpose
Detects raw memory routines (`memset`, `memcpy`, `memmove`) applied to C++ record types where the operation is undefined or semantically unsafe because construction or copying is non-trivial.

## Important APIs/Data Structures
`RawMemoryCallOnNonTrivialTypeCheck` derives from `ClangTidyCheck`; the implementation adds custom `AST_MATCHER`s for `CXXRecordDecl` trivial default construction and trivial copyability, plus option state for ignored function names. Includes visible here: `RawMemoryCallOnNonTrivialTypeCheck.h`, `../utils/OptionsUtils.h`, `clang/AST/Decl.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`, `clang/ASTMatchers/ASTMatchersInternal.h`, `clang/ASTMatchers/ASTMatchersMacros.h`, `llvm/ADT/StringRef.h`. Defined functions/methods include `RawMemoryCallOnNonTrivialTypeCheck::RawMemoryCallOnNonTrivialTypeCheck`, `RawMemoryCallOnNonTrivialTypeCheck::storeOptions`, `RawMemoryCallOnNonTrivialTypeCheck::registerMatchers`, `utils::options::parseListPair`, `RawMemoryCallOnNonTrivialTypeCheck::check`. Declared classes include `is`, `is`. Option keys/constants referenced here include `, `. This file registers 3 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `CXXRecordDecl, isTriviallyDefaultConstructible`, `CXXRecordDecl, isTriviallyCopyable`. Diagnostic fragments include: `calling %0 on a non-trivially default `; `calling %0 on a non-trivially copyable class is undefined`; `consider using comparison operators instead of calling %0`.

## Control Flow
The matcher binds calls to raw memory functions, peels casts around destination/source operands, binds affected record declarations, and `check()` selects the warning by which memory routine matched.

## Dependencies
Uses AST matchers, `ClangTidyOptions`, record type traits from Clang AST, and clang-tidy diagnostic/fix infrastructure. Includes visible here: `RawMemoryCallOnNonTrivialTypeCheck.h`, `../utils/OptionsUtils.h`, `clang/AST/Decl.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`, `clang/ASTMatchers/ASTMatchersInternal.h`, `clang/ASTMatchers/ASTMatchersMacros.h`, `llvm/ADT/StringRef.h`. Defined functions/methods include `RawMemoryCallOnNonTrivialTypeCheck::RawMemoryCallOnNonTrivialTypeCheck`, `RawMemoryCallOnNonTrivialTypeCheck::storeOptions`, `RawMemoryCallOnNonTrivialTypeCheck::registerMatchers`, `utils::options::parseListPair`, `RawMemoryCallOnNonTrivialTypeCheck::check`. Declared classes include `is`, `is`. Option keys/constants referenced here include `, `. This file registers 3 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `CXXRecordDecl, isTriviallyDefaultConstructible`, `CXXRecordDecl, isTriviallyCopyable`. Diagnostic fragments include: `calling %0 on a non-trivially default `; `calling %0 on a non-trivially copyable class is undefined`; `consider using comparison operators instead of calling %0`.

## Integration Points
Registered as a bugprone clang-tidy check and integrates through `registerMatchers`, `check`, and `storeOptions`; it cooperates with user configuration that suppresses selected raw-memory functions.

## Risks
False negatives are possible through casts or wrapper functions not represented by the matcher; false positives can arise around intentionally byte-oriented storage patterns that still spell concrete class objects.

## Test/Build Signals
Build signals are matcher compilation, option serialization, and diagnostic text selection for the three raw-memory call families; no standalone test harness is embedded in these files.
