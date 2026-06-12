# Research: sources/llvm-project/libc/src/__support/error_or.h

## Purpose
Provides libc's small `ErrorOr<T>` alias for returning either a value or an integer error code.

## Important APIs/Data Structures
- `template <class T> using ErrorOr = cpp::expected<T, int>;` is the primary result type.
- `using Error = cpp::unexpected<int>;` is the helper for constructing error results.

## Control Flow
- There is no runtime control flow in the active implementation; behavior is delegated to `cpp::expected`.
- A previous custom union-based implementation remains commented out as design history.

## Dependencies
- Depends on libc's `CPP/expected.h` and namespace config.
- Error payloads are plain `int`, aligning with errno-style failure reporting.

## Integration Points
- Used by support code that must avoid exceptions while still making success/failure explicit.
- Callers should use `has_error`, value access, or expected-style APIs provided by libc's `cpp::expected`.

## Risks
- The semantics are only as strong as the local `cpp::expected` implementation; migration from the commented API may require caller updates.
- Integer-only errors lose domain specificity unless call sites document errno-like values.

## Test/Build Signals
- Compile tests should cover value and error construction for move-only and trivially copyable payloads.
- ABI exposure should remain internal because this is a template alias over libc support types.
