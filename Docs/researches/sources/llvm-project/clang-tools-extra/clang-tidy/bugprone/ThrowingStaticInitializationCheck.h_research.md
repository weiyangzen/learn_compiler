# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ThrowingStaticInitializationCheck.h

## Purpose
Declares the bugprone check that reports static or thread_local object initialization paths whose constructor can throw when C++ exceptions are enabled.

## Important APIs/data structures
`ThrowingStaticInitializationCheck` derives from `ClangTidyCheck`, overrides option storage, matcher registration, diagnostics, and language gating, and stores an `AllowedTypes` string-list option.

## Control flow
Construction loads allowed type patterns. The implementation, outside this listed file, is expected to register AST matchers for static storage initialization and emit diagnostics from `check()`.

## Dependencies
Depends on `../ClangTidyCheck.h` and clang-tidy's matcher callback contract; language support requires `LangOpts.CPlusPlus && LangOpts.CXXExceptions`.

## Integration points
The CERT module in the listed subset registers this class as `cert-err58-cpp`; its native bugprone registration is not in this file list.

## Risks
The header exposes only configuration and callback shape, so behavior depends on implementation consistency for `AllowedTypes`, exception analysis, and static/thread_local filtering.

## Test/build signals
Build coverage comes from any target compiling the implementation with this header and from CERT module linkage that includes `ThrowingStaticInitializationCheck.h`.
