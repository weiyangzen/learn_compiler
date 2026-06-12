# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_signal_interceptors.inc

## Purpose
This include file implements the common `signal`, `sigaction`, and optional BSD `signal` interceptors used by sanitizer runtimes. Its job is to preserve sanitizer-managed fatal signal handling while still presenting a libc-compatible API to user code.

## Important APIs/Data Structures
The important entry points are the `INTERCEPTOR` definitions for `bsd_signal`, `signal`, and `sigaction_symname`, plus `InitializeSignalInterceptors` and the helper `real_sigaction`. The behavior is parameterized by macros such as `SIGNAL_INTERCEPTOR_SIGNAL_IMPL`, `SIGNAL_INTERCEPTOR_SIGACTION_IMPL`, and platform interception toggles.

## Control Flow
Each interceptor first enters the common interception framework, checks `GetHandleSignalMode(signum)`, and either blocks user changes for exclusive sanitizer-owned signals or delegates to the real libc function. After successful user installs, the code updates sanitizer bookkeeping so cloaked handlers become visible as default handlers when required by policy.

## Dependencies
It depends on the interception library, sanitizer common/runtime flag helpers, platform interceptor macros, and signal-bookkeeping helpers like `SetSignalHandlerFromSanitizer` and `IsSignalHandlerFromSanitizer`.

## Integration Points
Runtimes include this file to materialize platform-specific signal interception without duplicating policy logic. The code also bridges sanitizer-owned fatal signal handlers with user-facing libc APIs and the internal `real_sigaction` helper.

## Risks
If `REAL(sigaction_symname)` is null, the file emits a warning and `sigaction` stops working, which the comments call out for some static UBSan link modes. Signal semantics differ intentionally between `signal()` and `sigaction()`, so callers or maintainers can easily misread the cloaking behavior if they only inspect one path.

## Test/Build Signals
Build signals come from the interception macros being defined correctly for the target libc. Runtime checks should cover exclusive-signal handling, handler cloaking/uncloaking, and initialization only occurring once.
