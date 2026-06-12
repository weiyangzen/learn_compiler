# Research: sources/gcc/libvtv/vtv_fail.cc

## Purpose
This source provides the standalone failure-path implementation for VTV. It logs failed verification attempts, optionally records a backtrace, prints a human-facing failure line to `stderr`, and ultimately terminates the process through `__fortify_fail`/`abort` unless the user has replaced the public fail hook or disabled aborts for debugging.

## Important APIs/Data Structures
- Important externally visible APIs are `__vtv_verify_fail`, `__vtv_verify_fail_debug`, and `__vtv_really_fail` from `vtv_fail.h`.
- Internal helpers include `log_error_message`, `vtv_fail`, and the `SET_HANDLE_HANDLE_BIT`/`is_set_handle_handle` encoding used to decode whether a map variable points directly to a set or indirectly to another handle.
- `vtv_no_abort` is a debugging override.

## Control Flow
`__vtv_verify_fail_debug` first writes a caller-supplied message to the log, then delegates to the public `__vtv_verify_fail` hook and records if control unexpectedly returns.
`__vtv_verify_fail` logs the failed set/vptr lookup, emits a backtrace request, and then calls `vtv_fail`, which writes a short failure line to `stderr` and typically ends the process via `__vtv_really_fail`.

## Dependencies
It depends on `vtv_utils.h` for log helpers, `execinfo.h` on non-Windows platforms, `unistd.h`, and optionally glibc's `__fortify_fail`.

## Integration Points
The runtime verifier in `vtv_rts.cc` calls these hooks whenever a candidate vtable pointer is not found in the validated set. The test harness also replaces `__vtv_verify_fail` in several files to exercise the documented override path.

## Risks
- This file overlaps conceptually with failure helpers also present in `vtv_rts.cc`; if both implementations are ever linked into the same final object set, symbol duplication would be a real risk.
- The pointer-tagging logic assumes low alignment bits are free, which is true for the intended set-handle pointers but should stay in sync with the runtime.

## Test/Build Signals
The signal is visible failure logging and process termination on a bad vptr, unless a test or user override intentionally changes that policy.
