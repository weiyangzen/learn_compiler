# Research: sources/llvm-project/lldb/include/lldb/ValueObject/ValueObjectUpdater.h

## Purpose
Declares a small helper that keeps the user-facing value object synchronized with stop-ID changes and dynamic/synthetic display policy.

## Important APIs/Data Structures
`ValueObjectUpdater` stores a root static `ValueObjectSP`, cached user `ValueObjectSP`, and the stop ID for which the cached user value is valid.

## Control Flow
`GetSP` checks the current process stop ID and, when needed, refreshes `m_user_valobj_sp` from the root using dynamic and synthetic value settings. `GetProcessSP` exposes the root's process.

## Dependencies
Depends directly on `ValueObject.h`.

## Integration Points
Used by clients that hold onto a value across stops but want the visible view to track runtime type and synthetic formatting changes.

## Risks
Correctness depends on process stop IDs; process-less values or reused stop IDs require careful implementation behavior. Cached pointers must not outlive the root's manager.

## Test/Build Signals
Tests should cover stop changes, dynamic type changes, synthetic toggles, process-less roots, and repeated `GetSP` cache hits.
