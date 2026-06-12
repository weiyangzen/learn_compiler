# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/BoolPointerImplicitConversionCheck.cpp

Purpose
- Implements `bugprone-bool-pointer-implicit-conversion`, which warns when an `if` condition implicitly converts a `bool *` to `bool` and appears not to dereference the pointer.

Important APIs/data structures
- Registers `ifStmt` matches containing `implicitCastExpr` with cast kind `CK_PointerToBoolean` from pointer-to-bool type.
- Binds declaration or member references as `expr` and the containing `if` as `if`.
- Helper `checkImpl()` uses secondary matcher searches over the matched `IfStmt` to suppress cases where the pointer is dereferenced, indexed, passed to calls, or deleted.

Control flow
- `registerMatchers()` filters out negated conditions, template instantiations, and non-decl/member sources.
- `check()` identifies the referenced declaration and builds a matcher that finds later references to the same declaration.
- `checkImpl()` ignores macros and suppresses likely intentional pointer checks before emitting a diagnostic with a fix-it inserting `*` before the reference.

Dependencies
- Depends on AST matcher traversal `TK_AsIs`, cast-kind semantics, and clang-tidy diagnostics/fix-its.

Integration points
- Registered as `bugprone-bool-pointer-implicit-conversion` in the bugprone module.
- Provides a localized fix-it that can feed clang-tidy's automatic fixing pipeline.

Risks
- Suppression by any call argument is conservative and may hide real pointer-to-bool mistakes.
- The fix-it is only safe for simple references/member expressions; this is why calls and macros are avoided.
- The source contains a typo in a comment (`paremater`), not a functional issue.

Test/build signals
- Tests should include plain variables, member expressions, macro references, negation, dereference inside body, array subscript, call/delete use, templates, and fix-it verification.
