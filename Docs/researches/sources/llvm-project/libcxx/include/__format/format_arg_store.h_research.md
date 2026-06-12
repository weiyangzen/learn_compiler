# Research: sources/llvm-project/libcxx/include/__format/format_arg_store.h

## Purpose
This header builds the temporary argument store returned by `make_format_args`. It determines the erased format-argument kind for each supplied type, normalizes values into `basic_format_arg`, and chooses packed or unpacked storage.

## Important APIs/Data Structures
- `__determine_arg_t<Context, T>()` maps source types to `__arg_t` alternatives.
- `__is_bounded_array_of` detects character arrays for string-view storage.
- `__create_format_arg<Context>(T&)` performs type validation and value normalization.
- `__create_packed_storage` stores value unions plus a packed 64-bit type word.
- `__store_basic_format_arg` stores complete `basic_format_arg` records for larger packs.
- `__packed_format_arg_store`, `__unpacked_format_arg_store`, and `__format_arg_store<Context, Args...>` are the concrete backing stores.

## Control Flow
For each argument, compile-time overload resolution chooses a standard category: bool, character, signed/unsigned integer, floating-point, character pointer/array, string/string_view, void pointer/null pointer, or handle. `__create_format_arg` then casts smaller integer types to the canonical storage type, turns strings and arrays into `basic_string_view`, validates null-terminated arrays, canonicalizes pointers to `const void*`, or constructs a handle. The store constructor packs tags and values when the number of arguments fits in the packed representation, otherwise it writes full `basic_format_arg` objects.

## Dependencies
The file depends on format concepts and `format_arg.h`, type traits for extent/integer limits/const removal, `same_as`, strings and string views, and 128-bit integer support through the lower-level argument representation.

## Integration Points
`make_format_args` in `format_functions.h` returns this store, `basic_format_args` consumes it, and compile-time format-string checking reuses `__determine_arg_t` with a compile-time context to validate replacement fields.

## Risks
The store holds references or views into supplied arguments rather than owning data, so lifetime is critical. Character arrays must be null-terminated. The unconstrained handle fallback must be paired with the not-formattable overload to produce clear static assertions. Packed storage relies on the fixed `__arg_t` encoding width.

## Test/Build Signals
Tests should cover canonicalization of every standard argument type, char-to-wchar formatting, bounded arrays, strings with custom traits/allocators, pointer/nullptr handling, non-formattable static assertions, packed boundary size, and large argument packs that force unpacked storage.
