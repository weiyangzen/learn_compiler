# Research: sources/llvm-project/libcxx/include/__format/format_arg.h

## Purpose
This header defines libc++'s stored representation for erased format arguments. It implements `basic_format_arg`, its handle path for user-defined formatters, packed type tags, and visitor functions used by the format engine.

## Important APIs/Data Structures
- `std::__format::__arg_t` classifies stored alternatives: booleans, character type, integral widths, floating-point types, string/pointer forms, and handles.
- `__packed_arg_t_bits`, `__packed_arg_t_mask`, `__packed_types_max`, `__use_packed_format_arg_store`, and `__get_packed_type` support compact storage for small argument packs.
- `__basic_format_arg_value<Context>` is the union storing the actual argument value or a handle wrapper.
- `basic_format_arg<Context>` stores `__value_` plus `__type_` and exposes `operator bool`.
- `basic_format_arg<Context>::handle::format` invokes the erased formatter for user-defined types.
- `__visit_format_arg` is the internal visitor; `visit_format_arg` and C++26 `basic_format_arg::visit` provide user-visible visiting.

## Control Flow
Argument stores create `basic_format_arg` objects with a type tag and value union. Visitors switch on `__type_` and invoke the supplied callable with the matching stored alternative. Internal visitors expose implementation extension types such as 128-bit integers directly, while user-visible visitors wrap those extension alternatives in a handle to preserve standard-observable behavior. Handles store a pointer to the original object and a function pointer that constructs the appropriate formatter, parses the spec, and formats through the active context.

## Dependencies
The header depends on format concepts, parse context, `invoke`, forwarding/move utilities, `addressof`, `conditional_t`, `remove_const_t`, `monostate`, `string_view`, and optional 128-bit integer support. It also relies on formatter aliases provided by `basic_format_context`.

## Integration Points
`format_arg_store.h` constructs these objects; `format_args.h` retrieves them; `format_functions.h` visits them during replacement-field handling. Formatter specializations are reached through the handle thunk for non-builtin formattable types.

## Risks
The `__arg_t` order and bit width are ABI-sensitive because packed stores encode tags into 64 bits. Incorrect handling of extension alternatives could leak non-standard types through user-visible APIs. Handles reference original arguments, so argument lifetime must outlive formatting. Retargeted contexts currently have limitations for handles.

## Test/Build Signals
Tests should cover every `__arg_t` category, packed and unpacked stores, invalid/missing argument lookup, user-defined formatter handles, C++26 `visit`, deprecated `visit_format_arg`, 128-bit support when enabled, and the libc++ ABI test referenced by the enum comment.
