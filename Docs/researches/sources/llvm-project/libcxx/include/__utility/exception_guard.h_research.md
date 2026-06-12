# Research: sources/llvm-project/libcxx/include/__utility/exception_guard.h

## Purpose
Implements an RAII rollback guard used to provide strong exception guarantees in libc++ algorithms and containers.

## Important APIs/Data Structures
`__exception_guard_exceptions<Rollback>`, `__exception_guard_noexceptions<Rollback>`, alias `__exception_guard<Rollback>`, and factory `__make_exception_guard` manage rollback completion.

## Control Flow
With exceptions enabled, construction stores a rollback callable and marks incomplete; destruction invokes rollback unless `__complete()` was called. Move construction transfers responsibility. In no-exceptions builds, the guard stores only completion state and never invokes rollback.

## Dependencies
Uses constructibility traits, `move`, and config exception macros.

## Integration Points
Used by allocation/construction code such as vector growth and `__small_buffer` to clean up partial work.

## Risks
Rollback callables must be noexcept-safe enough for destructors. Forgetting `__complete()` rolls back successful work; moving guards must leave the source completed.

## Test/Build Signals
Unit tests should simulate throwing construction, successful completion, move transfer, and no-exceptions build behavior.
