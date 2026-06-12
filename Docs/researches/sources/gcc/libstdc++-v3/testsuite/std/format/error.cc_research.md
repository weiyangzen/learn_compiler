# Research: sources/gcc/libstdc++-v3/testsuite/std/format/error.cc

## Purpose
Verifies basic type and message behavior for `std::format_error`.

## Important APIs/Data Structures
Key APIs are `std::format_error`, its inheritance from `std::runtime_error`, and `what()` after construction from both `const char*` and `std::string`.

## Control Flow
Two top-level `static_assert`s check the inheritance relationship, `test_what` constructs two exceptions and confirms their message text contains the original payloads, and `main` just runs that helper.

## Dependencies
It depends on `<format>`, `<string>`, and `testsuite_hooks.h`.

## Integration Points
This is the minimal exception-behavior regression check for the formatting subsystem.

## Risks
It only checks substring preservation in `what()`, not exact message storage or allocation behavior.

## Test/Build Signals
Runtime success under the `dg-do run` directive is the expected signal.
