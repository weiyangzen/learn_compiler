# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/NSInvocationArgumentLifetimeCheck.h

## Purpose
Declares the Objective-C clang-tidy check `NSInvocationArgumentLifetimeCheck`.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck` and exposes the check lifecycle hooks used by its implementation; most headers provide an inline constructor and ObjC language gating.

## Control Flow
Control flow is callback-based: clang-tidy constructs the check, calls `registerMatchers`, and later invokes `check` for bound AST nodes.

## Dependencies
Depends on `../ClangTidyCheck.h`; some headers include AST matcher declarations or language-standard headers when needed.

## Integration Points
Included by the matching `.cpp` and by `ObjCTidyModule.cpp` for registration under the `objc-*` check namespace.

## Risks
The header must keep language support and public hooks synchronized with implementation assumptions, especially ARC-only behavior for NSInvocation lifetime checking.

## Test/Build Signals
Build signal is successful module compilation; tests should verify the check is disabled outside supported Objective-C modes.
