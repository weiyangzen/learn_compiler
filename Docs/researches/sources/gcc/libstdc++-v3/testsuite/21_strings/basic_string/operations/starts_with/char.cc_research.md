# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/operations/starts_with/char.cc

## Purpose
This file verifies the C++20 `basic_string::starts_with` overload set and boundary semantics.
Relevant standard-mode signals in the file: `c++20`.

## Important APIs/Data Structures
- `std::string_view`
- `std::string`
- `__gnu_test::string`
- `starts_with()`
- VERIFY assertions from `testsuite_hooks.h`

## Control Flow
- Notable checks include: `cstr_in_slugs`; `sv_in_slugs`; `char_s`; `!cstr_in_worms`.

## Dependencies
- Header dependencies: `<testsuite_string.h>`, `<testsuite_hooks.h>`.

## Integration Points
- Integrates with the libstdc++ testsuite through `VERIFY`, so failures surface as harness assertion failures rather than custom diagnostics.
- Uses `__gnu_test::string` from `testsuite_string.h`, tying the test to the testsuite’s instrumented string facade rather than only `std::basic_string`.
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- The runtime checks are example-based, so untested sizes, encodings, and iterator categories can still hide edge-case bugs.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-do run { target c++20 } }`.
- Primary pass condition is that every `VERIFY` check holds at runtime.
