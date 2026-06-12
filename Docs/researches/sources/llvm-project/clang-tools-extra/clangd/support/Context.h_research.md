# Research: sources/llvm-project/clang-tools-extra/clangd/support/Context.h

## Purpose

Declares clangd's type-safe immutable context facility for passing request-local values without plumbing parameters everywhere.

## Important APIs and Data Structures

Important types are `Context`, `Key<T>`, `TypedAnyStorage<T>`, `WithContext`, `WithContextValue`, and the `Data` linked list storing key/value bindings.

## Control Flow

A caller derives a new context with a typed key and value, installs it with `WithContext`, and callees retrieve values through `Context::current().get()` or `getExisting()`.

## Dependencies

Depends on LLVM utility algorithms/compiler annotations and C++ memory/type traits.

## Integration Points

Used broadly by tracing, cancellation, logging context, and async task propagation in clangd.

## Risks

Values are immutable once stored, keys must have static-like identity, and large value chains can make lookup linear in context depth.

## Test and Build Signals

Signals are support unit tests for typed lookup, move-only context values, RAII restoration, and async propagation.
