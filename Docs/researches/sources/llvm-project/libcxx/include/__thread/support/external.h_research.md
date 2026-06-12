# Research: sources/llvm-project/libcxx/include/__thread/support/external.h

## Purpose

Declares the externally supplied low-level threading ABI for libc++ configurations that delegate thread primitives to a vendor or runtime integration layer.

## Important APIs and Data Structures

- This header is primarily declarative or macro/conditional glue; its useful API surface is exposed through included platform-specific declarations and inline aliases.

## Control Flow

The header maps standard-thread operations onto libc++ internal primitives and uses preprocessor gates to select the available backend, standard-version surface, and no-exceptions/no-thread configurations. Inline paths generally validate state, call low-level `__libcpp_*` functions, and translate nonzero platform return codes into system errors. Conditional surface: `_LIBCPP___THREAD_SUPPORT_EXTERNAL_H`, `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`.

## Dependencies

Direct includes are `<__config>`, `<__external_threading>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___THREAD_SUPPORT_EXTERNAL_H`, `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated below `std::thread`, mutexes, condition variables, `call_once`, and `this_thread`; the selected backend must match the platform ABI used by the rest of libc++.

## Risks

Thread primitives are sensitive to ABI, cancellation/interruption behavior, native handle lifetime, and errno-to-exception translation. Small changes can deadlock, detach incorrectly, or break timed waits on one backend.

## Test and Build Signals

Build signals include libc++ thread tests across pthread, C11, Windows, external, no-thread, and no-exceptions configurations where supported. Runtime signals include join/detach lifecycle, id comparisons, sleep timing tolerance, stop-token interaction, backend error propagation, and formatter/stream output tests.
