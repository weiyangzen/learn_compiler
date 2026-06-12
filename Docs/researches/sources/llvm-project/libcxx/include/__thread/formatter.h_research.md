# Research: sources/llvm-project/libcxx/include/__thread/formatter.h

## Purpose

Provides C++ formatter support for `std::thread::id`, delegating parse/format behavior through formatter infrastructure and string/stream conversion helpers.

## Important APIs and Data Structures

- Types and traits: `formatter`
- Aliases/typedefs: `_Tp`, `_Cp`
- Functions/operators/helpers: `parse`, `format`
- Template declarations: `3`

## Control Flow

The header maps standard-thread operations onto libc++ internal primitives and uses preprocessor gates to select the available backend, standard-version surface, and no-exceptions/no-thread configurations. Inline paths generally validate state, call low-level `__libcpp_*` functions, and translate nonzero platform return codes into system errors. Conditional surface: `_LIBCPP___THREAD_FORMATTER_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_STD_VER >= 23`, `_LIBCPP_HAS_THREADS`.

## Dependencies

Direct includes are `<__concepts/arithmetic.h>`, `<__config>`, `<__format/concepts.h>`, `<__format/format_parse_context.h>`, `<__format/formatter.h>`, `<__format/formatter_integral.h>`, `<__format/parser_std_format_spec.h>`, `<__thread/id.h>`, `<__type_traits/conditional.h>`, `<__type_traits/is_pointer.h>`, `<__type_traits/is_same.h>`, `<cstdint>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___THREAD_FORMATTER_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_STD_VER >= 23`, `_LIBCPP_HAS_THREADS`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by `<thread>`, `<jthread>`, formatters, chrono sleep utilities, synchronization code, and system-error throwing paths used when thread APIs fail.

## Risks

Thread primitives are sensitive to ABI, cancellation/interruption behavior, native handle lifetime, and errno-to-exception translation. Small changes can deadlock, detach incorrectly, or break timed waits on one backend. Standard-version gates must preserve the public API expected in each C++ dialect.

## Test and Build Signals

Build signals include libc++ thread tests across pthread, C11, Windows, external, no-thread, and no-exceptions configurations where supported. Runtime signals include join/detach lifecycle, id comparisons, sleep timing tolerance, stop-token interaction, backend error propagation, and formatter/stream output tests.
