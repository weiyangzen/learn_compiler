# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/NonCopyableObjectsCheck.cpp

## Purpose
Implements checks for unsafe non-pointer declarations or dereferences of opaque/non-copyable C/POSIX object types such as `FILE`, `pthread_cond_t`, and `pthread_mutex_t`.

## Important APIs/Data Structures
Matchers classify bad FILE-like types and POSIX synchronization types by declaration name. Bound nodes include the unsafe declaration, the matched type declaration, and dereference expressions.

## Control Flow
`registerMatchers` matches `FILE` variables/fields by value, POSIX parameters by value, and unary `*` expressions on either kind of bad type. `check` emits a declaration diagnostic suggesting pointer use, or an expression diagnostic warning that opaque structures should not be dereferenced.

## Dependencies
Uses clang AST matchers and declaration/type APIs.

## Integration Points
Registered as `misc-non-copyable-objects`; no options are exposed.

## Risks
The type list is hard-coded and name-based. POSIX and FILE types have intentionally different rules, so expanding the list requires care.

## Test/Build Signals
Tests should cover namespace-qualified `FILE`, POSIX parameter cases, fields, variables, dereferences, and legitimate pointer declarations.
