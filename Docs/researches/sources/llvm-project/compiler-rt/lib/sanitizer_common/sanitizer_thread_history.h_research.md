# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_thread_history.h

## Purpose
Declares the utility for printing thread creation history from a sanitizer `ThreadRegistry`.

## Important APIs and Data Structures
The sole API is `PrintThreadHistory(ThreadRegistry& registry, InternalScopedString& out)`. It relies on `ThreadRegistry` and `InternalScopedString`, with the registry declaration included through `sanitizer_thread_registry.h`.

## Control Flow
The header has no executable control flow. It exposes a formatting helper that callers pass a registry and output buffer to; the implementation performs locking and stack grouping.

## Dependencies
It includes `sanitizer_thread_registry.h`, which brings in thread context definitions, registry locking, and common sanitizer string types.

## Integration Points
Diagnostic code in sanitizer tools can include this header to add thread history details to reports. The implementation in `sanitizer_thread_history.cpp` uses registry callbacks and StackDepot.

## Risks
Because this is only a declaration, risks come from misuse: callers need a valid registry whose contexts contain meaningful parent and stack ids. The file comment contains a typo in "history" but has no behavioral impact.

## Test and Build Signals
Build signal is successful inclusion wherever thread history diagnostics are compiled. Runtime signal is report output produced by the `.cpp` implementation for populated registries.
