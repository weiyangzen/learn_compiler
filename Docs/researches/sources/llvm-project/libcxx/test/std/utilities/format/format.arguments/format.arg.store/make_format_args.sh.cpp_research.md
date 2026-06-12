# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.arguments/format.arg.store/make_format_args.sh.cpp

## Purpose
This shell-driven compile test verifies that formatting a `char` argument into a `wchar_t` format context works regardless of whether plain `char` is signed or unsigned.

## Important APIs/Data Structures
The API under test is `std::make_format_args<basic_format_context<back_insert_iterator<basic_string<wchar_t>>, wchar_t>>(char&)`. The important rule is the standard conversion of `char` to `wchar_t` for wide character format contexts.

## Control Flow
The test driver compiles the file twice, once with `-fsigned-char` and once with `-funsigned-char`. The `test()` function creates a `char` lvalue and passes it into the wide context `make_format_args` instantiation.

## Dependencies
The file includes `<format>`, `<iterator>`, `<string>`, and `test_macros.h`. It is unsupported without wide characters and before C++20.

## Integration Points
This targets the argument normalization layer used by wide-format calls before formatter dispatch. It is a narrow regression guard for signedness-dependent overload selection.

## Risks
Implementations can accidentally route `char` through integer storage for wide contexts, especially on platforms where `char` signedness differs. Such regressions may only appear under one compiler flag.

## Test/Build Signals
Success is syntax-only compilation under both signedness modes. No runtime output is expected.
