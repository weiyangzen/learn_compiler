# Research: sources/llvm-project/libcxx/include/__thread/poll_with_backoff.h

## Purpose

Defines an internal polling helper that repeatedly evaluates a predicate while applying a backoff policy until success or timeout.

## Important APIs and Data Structures

- Types and traits: `__backoff_results`, `__poll_with_backoff_results`, `__spinning_backoff_policy`
- Functions/operators/helpers: `__libcpp_thread_poll_with_backoff`, `__backoff`
- Template declarations: `1`

## Control Flow

The header maps standard-thread operations onto libc++ internal primitives and uses preprocessor gates to select the available backend, standard-version surface, and no-exceptions/no-thread configurations. Inline paths generally validate state, call low-level `__libcpp_*` functions, and translate nonzero platform return codes into system errors. Conditional surface: `_LIBCPP___THREAD_POLL_WITH_BACKOFF_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`.

## Dependencies

Direct includes are `<__chrono/duration.h>`, `<__chrono/high_resolution_clock.h>`, `<__config>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___THREAD_POLL_WITH_BACKOFF_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by `<thread>`, `<jthread>`, formatters, chrono sleep utilities, synchronization code, and system-error throwing paths used when thread APIs fail.

## Risks

Thread primitives are sensitive to ABI, cancellation/interruption behavior, native handle lifetime, and errno-to-exception translation. Small changes can deadlock, detach incorrectly, or break timed waits on one backend.

## Test and Build Signals

Build signals include libc++ thread tests across pthread, C11, Windows, external, no-thread, and no-exceptions configurations where supported. Runtime signals include join/detach lifecycle, id comparisons, sleep timing tolerance, stop-token interaction, backend error propagation, and formatter/stream output tests.
