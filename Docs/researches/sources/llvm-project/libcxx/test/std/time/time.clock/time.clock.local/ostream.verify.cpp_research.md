# Research: sources/llvm-project/libcxx/test/std/time/time.clock/time.clock.local/ostream.verify.cpp

## Purpose
This libc++ verify test checks that invalid stream insertion for `std::chrono::local_time` ostream.cpp conformance is rejected with the expected diagnostics.

## Important APIs/Data Structures
Primary APIs/data structures are `local_time`, `duration`, `local_days`, `days`, `weeks`, `months`, `years`, `operator<<`, `std::basic_stringstream`, `locale-sensitive formatting`. Local aliases/helpers are `rep`.

## Control Flow
The file is compiled in libc++ verify mode; constrained stream insertion expressions are instantiated only far enough to check the expected compile-time diagnostics.

## Dependencies
Direct includes are `<chrono>`, `<ratio>`, `<sstream>`, `<type_traits>`. Libc++ test support dependencies are no libc++ test helper headers.

## Integration Points
Integrated through local-time formatting tests; it checks that `local_time` output delegates through the intended system-time formatting path without inheriting the wrong constraints.

## Risks
The risk is accidentally making `local_time` stream insertion inherit `sys_time` constraints or diagnostics, rejecting valid local-time formatting cases or accepting invalid ones.

## Test/Build Signals
lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-localization`; `UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME`; `XFAIL: availability-fp_to_chars-missing`; expected result is verify-mode diagnostic matching; 0 `static_assert` checks; 0 runtime/test-macro assertions; 89 source lines.
