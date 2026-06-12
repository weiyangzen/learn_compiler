# Research: sources/llvm-project/libc/src/__support/threads/callonce.h

## Purpose
Provides the platform-independent `callonce()` wrapper for one-time initialization.

## Important APIs/Data Structures
`callonce<CallOnceCallback>(CallOnceFlag *, callback)` delegates to platform-provided `CallOnceFlag`, `callonce_fastpath`, and `callonce_slowpath`.

## Control Flow
The wrapper checks the platform fast path first and returns immediately when the flag is finished. Otherwise it enters the slow path, which is responsible for synchronization and callback execution.

## Dependencies
Depends on config and optimization macros, and currently includes the Linux implementation only under `__linux__`.

## Integration Points
Used by libc components that require C11 `call_once`-style one-time initialization.

## Risks
The file hard-errors on unsupported platforms. Correctness depends entirely on the platform implementation using memory ordering sufficient to publish callback side effects.

## Test/Build Signals
Tests should run many concurrent callers, verify exactly one callback execution, and validate immediate fast-path returns after initialization. Non-Linux builds should expose whether another platform implementation is required.
