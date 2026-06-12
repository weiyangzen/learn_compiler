# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CastingThroughVoidCheck.cpp

Purpose
- Implements `bugprone-casting-through-void`, warning on two-step casts from non-void pointer-like source through `void*` to another non-void destination.

Important APIs/data structures
- Uses nested `explicitCastExpr` matchers binding `source_type`, `void_type`, `target_type`, and inner cast `cast`.

Control flow
- `registerMatchers()` finds an explicit cast whose source expression is an explicit cast to `void*`; `check()` reports the source, target, and void type and suggests `reinterpret_cast`.

Dependencies
- Depends on AST expression/type APIs and ASTMatchers.

Integration points
- Registered as `bugprone-casting-through-void`; header limits to C++ and spelled-source traversal.

Risks
- Matcher is intentionally syntactic and may not cover every cast spelling; diagnostic location is the inner cast expression location.

Test/build signals
- Tests should cover C-style casts, `static_cast<void*>` chains, non-void targets, valid void-pointer casts, macro/source traversal, and C++ mode gating.
