# Research: sources/llvm-project/libcxx/include/__thread/thread.h

## Purpose

Defines the public `std::thread` class shell, native handle plumbing, thread id integration, and helper machinery for launching callable objects.

## Important APIs and Data Structures

- Types and traits: `__thread_specific_ptr`, `__thread_struct`, `__thread_struct_imp`, `__assoc_sub_state`, `hash`, `__thread_invoke_pair`, `thread`
- Aliases/typedefs: `pointer`, `id`, `native_handle_type`, `_TSPtr`, `_Gp`, `_InvokePair`, `_PairPtr`
- Functions/operators/helpers: `__thread_local_data`, `__thread_struct`, `~__thread_struct`, `notify_all_at_thread_exit`, `__make_ready_at_thread_exit`, `__thread_specific_ptr`, `__at_thread_exit`, `~__thread_specific_ptr`, `get`, `set_pointer`, `__libcpp_tls_create`, `__thread_execute`, `__thread_proxy`, `__p`, `__thread_invoke_pair`, `__tsp_`, `__fn_`, `__thread_proxy_cxx03`, `thread`, `__t_`, `__tsp`, `_Gp`, `__throw_system_error`, `__pp`
- Template declarations: `14`

## Control Flow

The header maps standard-thread operations onto libc++ internal primitives and uses preprocessor gates to select the available backend, standard-version surface, and no-exceptions/no-thread configurations. Inline paths generally validate state, call low-level `__libcpp_*` functions, and translate nonzero platform return codes into system errors. Conditional surface: `_LIBCPP___THREAD_THREAD_H`, `_LIBCPP_HAS_LOCALIZATION`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_HAS_THREADS`, `_LIBCPP_HAS_LOCALIZATION`, `_LIBCPP_CXX03_LANG`, `_LIBCPP_CXX03_LANG`.

## Dependencies

Direct includes are `<__assert>`, `<__condition_variable/condition_variable.h>`, `<__config>`, `<__exception/terminate.h>`, `<__functional/hash.h>`, `<__functional/unary_function.h>`, `<__locale>`, `<__memory/addressof.h>`, `<__memory/unique_ptr.h>`, `<__mutex/mutex.h>`, `<__system_error/throw_system_error.h>`, `<__thread/id.h>`, `<__thread/support.h>`, `<__type_traits/decay.h>`, `<__type_traits/enable_if.h>`, `<__type_traits/invoke.h>`, `<__type_traits/is_constructible.h>`, `<__type_traits/is_same.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___THREAD_THREAD_H`, `_LIBCPP_HAS_LOCALIZATION`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_HAS_THREADS`, `_LIBCPP_HAS_LOCALIZATION`, `_LIBCPP_CXX03_LANG`, `_LIBCPP_CXX03_LANG`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by `<thread>`, `<jthread>`, formatters, chrono sleep utilities, synchronization code, and system-error throwing paths used when thread APIs fail.

## Risks

Thread primitives are sensitive to ABI, cancellation/interruption behavior, native handle lifetime, and errno-to-exception translation. Small changes can deadlock, detach incorrectly, or break timed waits on one backend.

## Test and Build Signals

Build signals include libc++ thread tests across pthread, C11, Windows, external, no-thread, and no-exceptions configurations where supported. Runtime signals include join/detach lifecycle, id comparisons, sleep timing tolerance, stop-token interaction, backend error propagation, and formatter/stream output tests.
