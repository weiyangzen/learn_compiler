# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.arguments/format.arg.store/make_format_args.pass.cpp

## Purpose
This test verifies `std::make_format_args` for narrow `std::format_context`. It checks that arguments must be lvalues and that the produced store has libc++'s expected internal type.

## Important APIs/Data Structures
The key API is `std::make_format_args`. The file defines a `can_make_format_args` concept and observes `std::__format_arg_store<std::format_context, int, nullptr_t, bool, char>` through a libc++ static assertion.

## Control Flow
Compile-time concept checks accept `int&` and reject prvalue/rvalue `int`. `main()` creates lvalue arguments, builds a store, and checks its exact implementation type under `LIBCPP_STATIC_ASSERT`.

## Dependencies
The test includes `<format>`, `<iterator>`, `<string>`, `<cassert>`, `test_basic_format_arg.h`, and `test_macros.h`. The exact store type check is libc++-specific.

## Integration Points
`make_format_args` feeds `std::basic_format_args` and all formatting functions. Its lvalue-only constraint protects against dangling references in format argument stores.

## Risks
Changing the store representation can intentionally break the libc++ implementation-detail assertion. More importantly, weakening the lvalue constraint can introduce lifetime bugs for formatting arguments.

## Test/Build Signals
Success is clean C++20-or-newer compilation and a zero runtime exit. Static assertion failures point to constraint or internal store type regressions.
