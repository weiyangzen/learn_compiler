# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.context/format.context/arg.pass.cpp

## Purpose
This test validates `basic_format_context::arg(size_t) const`, which retrieves runtime formatting arguments from a context.

## Important APIs/Data Structures
The test uses `std::basic_format_context<OutIt, CharT>`, `std::make_format_args`, `std::basic_format_args`, and `context.arg(i)`. `test_basic_format_arg` checks the retrieved alternatives.

## Control Flow
For each enabled character type, the test stores `bool`, `CharT`, `int`, and `basic_string<CharT>` arguments, creates a context, verifies all valid indices are truthy, verifies the first out-of-range index is empty, and checks each value.

## Dependencies
It includes `<format>`, `<iterator>`, `<cassert>`, `test_basic_format_arg.h`, `test_format_context.h`, `test_macros.h`, and `make_string.h`. It skips a known GCC always-inline issue.

## Integration Points
Formatter implementations access dynamic width, precision, and ordinary replacement arguments through the context. This test ensures the context forwards `basic_format_args` correctly.

## Risks
The argument store must outlive the context; the test keeps it alive explicitly. Regressions in string normalization or out-of-range empty values affect many formatter tests.

## Test/Build Signals
Success is runtime assertion success and `ASSERT_NOEXCEPT(context.arg(0))`. Internal `args.__size()` is checked under `LIBCPP_ASSERT`.
