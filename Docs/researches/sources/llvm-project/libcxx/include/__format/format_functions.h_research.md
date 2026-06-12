# Research: sources/llvm-project/libcxx/include/__format/format_functions.h

## Purpose
This header implements the top-level C++20/C++26 formatting APIs and the shared parser loop behind them. It provides `format`, `vformat`, `format_to`, `format_to_n`, `formatted_size`, format-string validation, argument creation helpers, and locale overloads.

## Important APIs/Data Structures
- `format_args` and `wformat_args` alias `basic_format_args` for the standard contexts.
- `make_format_args` and `make_wformat_args` create `__format_arg_store` objects.
- `__compile_time_handle` and `__compile_time_basic_format_context` support consteval validation of `basic_format_string`.
- `basic_format_string`, `format_string`, and `wformat_string` perform compile-time checking; C++26 adds `dynamic_format` wrappers.
- `__handle_replacement_field` parses one replacement field and dispatches to the correct formatter.
- `__format::__vformat_to` is the core loop for literal copying, escaped braces, and replacement fields.
- Public APIs include `vformat_to`, `format_to`, `vformat`, `format`, `format_to_n`, and `formatted_size`, with locale overloads when localization is enabled.

## Control Flow
Compile-time format strings instantiate a dummy context with argument type tags and handle parsers, then run the same replacement-field parser in a consteval constructor. At runtime, `vformat_to` creates a parse context and format context, scans the format string, copies ordinary characters, resolves `{{` and `}}`, and delegates replacement fields to `__handle_replacement_field`. That function parses the argument id, optionally parses the format spec with the argument's formatter, calls `format`, and requires a closing brace. String-returning APIs format into allocating buffers; `format_to_n` uses a truncating/counting buffer; `formatted_size` uses a counting buffer. Locale overloads pass the locale through context creation.

## Dependencies
This header includes nearly the full format stack: buffers, argument storage and views, contexts, parse contexts, formatter specializations for core scalar/string types, parser specs, `format_to_n_result`, iterators, optional/string/string_view/array, and optional locale support.

## Integration Points
It is the central integration point between user-facing `<format>` APIs and all internal formatter implementations. `basic_format_string` uses `format_arg_store` type classification, formatters use parse contexts and format contexts, and output helpers consume the buffers selected here.

## Risks
The core parser must maintain standard indexing rules, escaped-brace handling, and precise diagnostics. Compile-time and runtime validation share code but use different contexts, so divergence can create constexpr-only or runtime-only bugs. The constant-folding optimization relies on compiler builtins and must be observationally equivalent. Locale and wide-character branches increase configuration surface.

## Test/Build Signals
Tests should cover automatic/manual argument numbering, escaped braces, missing braces, dynamic width/precision validation, user-defined formatter handles, compile-time rejection through `format_string`, C++26 `dynamic_format`, all public API overloads, locale overloads, `format_to_n` count semantics, `formatted_size`, wide-character builds, and no-localization builds.
