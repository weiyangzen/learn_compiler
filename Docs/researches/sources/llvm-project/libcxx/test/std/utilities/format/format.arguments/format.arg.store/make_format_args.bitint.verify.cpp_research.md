# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.arguments/format.arg.store/make_format_args.bitint.verify.cpp

## Purpose
This negative diagnostic test verifies that `std::make_format_args` rejects `_BitInt(N)` values wider than libc++'s available integer format storage slots.

## Important APIs/Data Structures
The central API is `std::make_format_args`. The tested data types are signed and unsigned `_BitInt(129)`, plus `_BitInt(256)` when available. Expected diagnostics are static assertions mentioning unsupported signed or unsigned integers.

## Control Flow
When Clang `_BitInt` support and sufficient maximum width are available, functions construct oversized bit-ints and pass them to `make_format_args`, expecting compile-time errors. Otherwise the file uses `expected-no-diagnostics` to remain valid on unsupported targets.

## Dependencies
The file includes `<format>` and `test_macros.h`. It depends on compiler extension macros `TEST_HAS_EXTENSION(bit_int)` and `__BITINT_MAXWIDTH__`.

## Integration Points
It pins the interaction between libc++ integer type traits and the internal format argument storage dispatch. It is tied to `__format_arg_store`'s storage choices for integer categories.

## Risks
If dispatch changes to silently accept unsupported wide bit integers, formatting may compile but lack a valid runtime representation. Conversely, diagnostic text changes can require updating the verify expectations.

## Test/Build Signals
In supported `_BitInt` configurations, success means the expected compile-time errors are emitted. In unsupported configurations, success means no diagnostics.
