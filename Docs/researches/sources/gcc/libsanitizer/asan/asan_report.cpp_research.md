# Research: sources/gcc/libsanitizer/asan/asan_report.cpp

## Purpose
Implements ASan’s error reporting pipeline: formatting, error-object creation, callback dispatch, current-report queries, and selected semantic checks such as invalid pointer-pair detection. This file is the main bridge from “shadow check failed” to a concrete user-visible diagnostic.

## Important APIs/data structures
- Message buffering: `AppendToErrorMessageBuffer`, `error_report_callback`, `ErrorMessageBuffer`, `error_message_buf_mutex`.
- `PrintMemoryByte`, `ParseFrameDescription`.
- RAII report driver `class ScopedInErrorReport`.
- Report entry points: `ReportGenericError`, `ReportDeadlySignal`, `ReportDoubleFree`, `ReportOutOfMemory`, `ReportODRViolation`, container-parameter reports, and many allocator/string-specific variants.
- Public query/export APIs: `__asan_report_error`, `__asan_set_error_report_callback`, `__asan_describe_address`, `__asan_report_present`, `__asan_get_report_*`, `__sanitizer_ptr_sub`, `__sanitizer_ptr_cmp`.

## Control flow
Most report functions build a specific `Error*` object, wrap it in `ScopedInErrorReport`, and let the RAII destructor handle final printing, callbacks, stats, module maps, and process termination. `ScopedInErrorReport` acquires the thread registry and report lock, prints the banner, and on destruction optionally invokes `__asan_on_error`, prints the current error, logs a buffered copy, triggers a user callback, and aborts when required. `ReportGenericError` is the common path used by access checks; it can suppress duplicate PCs in recover mode, honor testing hooks, and then emit an `ErrorGeneric`. The pointer-pair helpers analyze whether two pointers refer into unrelated objects and report through a specialized error type when configured.

## Dependencies
- ASan descriptions, errors, flags, mapping, stack, thread, scariness scoring.
- LeakSanitizer module-refresh workaround on Linux/NetBSD.
- Sanitizer-common symbolizer, stack depot, report decorator, placement new, and reporting infrastructure.

## Integration points
- Called directly from interceptors, poisoning checks, allocator code, and signal handlers.
- Exposes the current-error query interface used by debuggers or embedding code.
- Uses thread registry and address-description helpers to contextualize each report.

## Risks
- Reporting happens under multiple locks and has explicit deadlock-avoidance logic with LSan/module enumeration; regressions here can freeze the process instead of reporting.
- Recover-mode duplicate-PC suppression uses a fixed-size pool and intentionally aborts if it fills unexpectedly.
- Query APIs only return meaningful data for certain error kinds, so external consumers must handle zeros/defaults.

## Test/build signals
- The large family of report helpers suggests broad indirect coverage via allocator, interceptor, and instrumentation tests.
- The weak default `__asan_on_error` symbol is a deliberate extensibility/test hook.
