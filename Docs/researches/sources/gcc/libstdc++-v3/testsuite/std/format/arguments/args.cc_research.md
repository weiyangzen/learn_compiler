# Research: sources/gcc/libstdc++-v3/testsuite/std/format/arguments/args.cc

## Purpose
Exercises the runtime container/view layer around `std::format_args`, `std::wformat_args`, and `basic_format_arg` visitation.

## Important APIs/Data Structures
Key APIs are `std::make_format_args`, `std::make_wformat_args`, `std::basic_format_arg`, `std::visit_format_arg`, the C++26 `basic_format_arg::visit`, and a custom `std::formatter<E>` that forces handle-based storage.

## Control Flow
Helper `equals` matches a visited stored value against an expected type/value, `test_empty` covers empty stores, `test_args` checks concrete stored argument categories, `test_member_visit` covers the member `visit` API when available, and `test_visited_as_handle` verifies that unsupported-but-formattable extension types are stored as handles before `main` walks several optional target types.

## Dependencies
It includes `<format>` and `testsuite_hooks.h`, and it is also conditioned by feature macros such as `__cpp_lib_format` plus target macros for extended integer and floating types.

## Integration Points
This is a core behavioral test for libstdc++'s format-argument erasure layer, which every `vformat`/`format_to` family entry point depends on.

## Risks
The file intentionally keeps some arg stores alive in local variables to avoid dangling references, which highlights a real lifetime hazard; the extended-type branches are target-dependent and easy to miss in narrow CI coverage.

## Test/Build Signals
It is a `dg-do run` test, with an additional warning expectation for deprecated `visit_format_arg` in `c++26`; runtime success means every `VERIFY` and `static_assert` passed.
