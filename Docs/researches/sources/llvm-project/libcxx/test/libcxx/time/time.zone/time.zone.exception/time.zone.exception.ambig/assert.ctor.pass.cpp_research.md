# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.exception/time.zone.exception.ambig/assert.ctor.pass.cpp

## Purpose
Checks hardening preconditions for constructing `std::chrono::ambiguous_local_time`.

## Important APIs/Data Structures
`ambiguous_local_time`, `local_time`, `local_info`, `sys_info`, and `TEST_LIBCPP_ASSERT_FAILURE`.

## Control Flow
`main` attempts construction with an invalid result value, `unique`, and `nonexistent`; each must assert because only `local_info::ambiguous` is valid.

## Dependencies
Includes `<chrono>` and `check_assertion.h`. Requires unix assertion testing, hardening, and tzdb-capable chrono.

## Integration Points
Protects exception object construction used when timezone local-time conversion finds an ambiguous time.

## Risks
The file validates libc++ hardening text, not portable standard exceptions. It only tests invalid inputs, not the successful ambiguous case.

## Test/Build Signals
Requires C++20, hardening mode extensive/debug, unix headers, and tzdb. Passing means precondition violations abort with the expected message.
