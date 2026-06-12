# Research: sources/llvm-project/libcxx/include/__thread/timed_backoff_policy.h

## Purpose

Defines an internal backoff policy that mixes spinning, yielding, and sleeping based on elapsed monotonic time.

## Important APIs and Data Structures

- Types and traits: `__libcpp_timed_backoff_policy`
- Functions/operators/helpers: `__libcpp_thread_sleep_for`, `__libcpp_thread_yield`

## Control Flow

The header maps standard-thread operations onto libc++ internal primitives and uses preprocessor gates to select the available backend, standard-version surface, and no-exceptions/no-thread configurations. Inline paths generally validate state, call low-level `__libcpp_*` functions, and translate nonzero platform return codes into system errors. Conditional surface: `_LIBCPP___THREAD_TIMED_BACKOFF_POLICY_H`, `_LIBCPP_HAS_THREADS`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`.

## Dependencies

Direct includes are `<__config>`, `<__thread/poll_with_backoff.h>`, `<__chrono/duration.h>`, `<__thread/support.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___THREAD_TIMED_BACKOFF_POLICY_H`, `_LIBCPP_HAS_THREADS`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by `<thread>`, `<jthread>`, formatters, chrono sleep utilities, synchronization code, and system-error throwing paths used when thread APIs fail.

## Risks

Thread primitives are sensitive to ABI, cancellation/interruption behavior, native handle lifetime, and errno-to-exception translation. Small changes can deadlock, detach incorrectly, or break timed waits on one backend.

## Test and Build Signals

Build signals include libc++ thread tests across pthread, C11, Windows, external, no-thread, and no-exceptions configurations where supported. Runtime signals include join/detach lifecycle, id comparisons, sleep timing tolerance, stop-token interaction, backend error propagation, and formatter/stream output tests.
