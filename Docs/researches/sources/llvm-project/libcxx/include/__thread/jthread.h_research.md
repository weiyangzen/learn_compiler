# Research: sources/llvm-project/libcxx/include/__thread/jthread.h

## Purpose

Implements the C++20 `std::jthread` wrapper that owns a `std::thread`, cooperates with stop tokens, and joins automatically at destruction.

## Important APIs and Data Structures

- Types and traits: `jthread`
- Aliases/typedefs: `id`, `native_handle_type`
- Functions/operators/helpers: `jthread`, `__stop_source_`, `__thread_`, `~jthread`, `request_stop`, `join`, `swap`, `joinable`, `get_id`, `id`, `detach`, `native_handle`, `get_stop_source`, `get_stop_token`, `hardware_concurrency`, `__init_thread`
- Template declarations: `2`

## Control Flow

The header maps standard-thread operations onto libc++ internal primitives and uses preprocessor gates to select the available backend, standard-version surface, and no-exceptions/no-thread configurations. Inline paths generally validate state, call low-level `__libcpp_*` functions, and translate nonzero platform return codes into system errors. Conditional surface: `_LIBCPP___THREAD_JTHREAD_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_STD_VER >= 20 && _LIBCPP_HAS_THREADS`.

## Dependencies

Direct includes are `<__config>`, `<__stop_token/stop_source.h>`, `<__stop_token/stop_token.h>`, `<__thread/id.h>`, `<__thread/support.h>`, `<__thread/thread.h>`, `<__type_traits/decay.h>`, `<__type_traits/invoke.h>`, `<__type_traits/is_constructible.h>`, `<__type_traits/is_same.h>`, `<__type_traits/remove_cvref.h>`, `<__utility/forward.h>`, `<__utility/move.h>`, `<__utility/swap.h>`, `<__undef_macros>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___THREAD_JTHREAD_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_STD_VER >= 20 && _LIBCPP_HAS_THREADS`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by `<thread>`, `<jthread>`, formatters, chrono sleep utilities, synchronization code, and system-error throwing paths used when thread APIs fail.

## Risks

Thread primitives are sensitive to ABI, cancellation/interruption behavior, native handle lifetime, and errno-to-exception translation. Small changes can deadlock, detach incorrectly, or break timed waits on one backend. Standard-version gates must preserve the public API expected in each C++ dialect.

## Test and Build Signals

Build signals include libc++ thread tests across pthread, C11, Windows, external, no-thread, and no-exceptions configurations where supported. Runtime signals include join/detach lifecycle, id comparisons, sleep timing tolerance, stop-token interaction, backend error propagation, and formatter/stream output tests.
