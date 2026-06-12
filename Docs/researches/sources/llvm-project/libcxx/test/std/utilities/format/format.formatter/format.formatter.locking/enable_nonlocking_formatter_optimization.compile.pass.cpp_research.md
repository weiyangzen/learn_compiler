# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.formatter.locking/enable_nonlocking_formatter_optimization.compile.pass.cpp

## Purpose
This compile-only test verifies `std::enable_nonlocking_formatter_optimization<T>` default values and standard specializations.

## Important APIs/Data Structures
The tested variable template is `std::enable_nonlocking_formatter_optimization<T>`. The matrix covers core scalar/string/pointer formatters, chrono types, thread IDs, range types, `vector<bool>` references, and user-defined opt-in/opt-out types.

## Control Flow
Helper functions perform static assertions by category. Core P0645 types are expected to be enabled; chrono, thread ID, ranges, and most library types are expected disabled. Two program-defined types verify the default false value and legal user specialization to true.

## Dependencies
The file includes many standard library headers plus `test_macros.h` and `min_allocator.h`, with conditional `<regex>` and `<thread>`. It is C++23-only.

## Integration Points
This trait controls an optimization path for formatter locking. It is separate from `std::formattable`; the test explicitly notes that non-formattable types can still specialize the trait.

## Risks
The main risk is enabling nonlocking optimization for formatters that are not safe under the required assumptions, especially ranges and chrono formatters with locale/state dependencies. New formatter specializations must decide whether the optimization applies.

## Test/Build Signals
Success is clean compilation. Static assertion failures identify a type whose optimization trait value changed unexpectedly.
