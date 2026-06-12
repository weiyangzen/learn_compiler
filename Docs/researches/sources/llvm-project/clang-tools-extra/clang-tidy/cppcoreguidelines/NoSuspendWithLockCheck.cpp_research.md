# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/NoSuspendWithLockCheck.cpp

## Purpose
Implements C++20 Core Guidelines CP.52 detection for coroutine suspension while a lock guard remains alive.

## Important APIs/data structures
Uses option `LockGuards`, matches `co_await`, `co_yield`, and dependent coawait expressions, builds CFGs, and relies on `utils::ExprSequence`.

## Control flow
`registerMatchers()` finds suspend expressions in a function compound statement that also contains a declaration of a configured lock guard type. `check()` builds a CFG for the block and reports when the lock declaration is sequenced before the suspend and the suspend occurs before or at the block's last statement, implying the guard is still live.

## Dependencies
Uses AST matchers, CFG construction with implicit/temporary destructors, expression sequencing utilities, option parsing, and C++20 language support from the header.

## Integration points
Registered as `cppcoreguidelines-no-suspend-with-lock` in the listed module.

## Risks
The lifetime analysis is block/sequence based and can miss complex scopes or custom lock types unless configured; dependent templates are excluded from instantiation matching.

## Test/build signals
Tests should cover standard lock guards, custom `LockGuards`, nested scopes, suspend before/after lock, last-statement behavior, CFG build failures, and C++20 gating.
