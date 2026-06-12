# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/thread/id/output.cc

## Purpose
Checks `std::thread::id` comparison, hashing, formatting, and output semantics. The source comments highlight: `Check stream insertion works without including <sstream>:`; `PR libstdc++/115099 - compilation error: format thread::id`.

## Important APIs/data structures
Core standard types include `std::ostream`, `std::thread::id`, `std::format`, `std::ostringstream`, `std::thread`, `std::wostringstream`, `std::is_default_constructible_v<std::formatter<std::thread::id`, `std::string`, `std::formattable<std::thread::id`, `std::enable_nonlocking_formatter_optimization<std::thread::id>`. Key member operations exercised are `join()`.

## Control flow
`main` drives `test_no_includes`, `test01`, `test02`. Threaded cases create worker threads or callbacks, synchronize through joins or shared state, and then assert the final observable behavior. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions. Compile-time branches use `static_assert` to validate type traits, feature macros, or API availability without executing code.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, POSIX thread support via `-pthread`, the configured gthreads backend, the standard threading runtime, formatter support for `std::thread::id`.

## Integration points
Integration points include real thread creation, joining, and OS scheduling, interaction between `<thread>` and the C++ formatting library.

## Risks
Primary risks are the file is also a regression guard for issue identifiers `115099`.

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-do run { target c++11 } }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-require-gthreads "" }. `VERIFY` assertions: 18. `static_assert` checks: 8. Named regression notes: `PR libstdc++/115099 - compilation error: format thread::id`.
