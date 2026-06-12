# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/UniqueptrDeleteReleaseCheck.cpp

## Purpose
Implements detection of `delete unique_ptr.release();` patterns and suggests resetting the `unique_ptr` instead.

## Important APIs/Data Structures
Option `PreferResetCall` chooses between replacement styles. The matcher identifies `std::unique_ptr` specializations whose deleter is `std::default_delete`, binding the delete expression, release member expression, and release call.

## Control Flow
The constructor reads `PreferResetCall` and `storeOptions` persists it. `registerMatchers` matches non-template-instantiation delete expressions whose argument is a `release()` call on a default-delete unique pointer object or pointer. `check` skips macro-origin release expressions, removes the `delete` prefix, and either rewrites `release` to `reset` or replaces the release-call suffix with ` = nullptr`, inserting `*` for arrow access when needed.

## Dependencies
Uses AST context/matchers, diagnostics, source locations, lexer ranges, and unique_ptr template specialization matching.

## Integration Points
Registered as `readability-uniqueptr-delete-release`; header declares C++ support and option storage.

## Risks
The matcher is limited to default deleters; custom deleter semantics are not rewritten. Arrow access requires extra dereference insertion. Template instantiations and macros are skipped for safety.

## Test/Build Signals
Tests should cover `= nullptr` and `reset()` modes, dot and arrow release calls, default versus custom deleters, template instantiations, and macro cases.
