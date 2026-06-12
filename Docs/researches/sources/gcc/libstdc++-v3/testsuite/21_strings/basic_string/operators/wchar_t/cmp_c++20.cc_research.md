# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/operators/wchar_t/cmp_c++20.cc

## Purpose
This file verifies non-member string operators and related overload resolution/regression behavior.
Relevant standard-mode signals in the file: `c++20`.

## Important APIs/Data Structures
- `std::wstring`
- `operator+` overloads
- `operator==` overloads
- `operator<` overloads
- `operator<=` overloads
- `operator<=>` overloads
- VERIFY assertions from `testsuite_hooks.h`
- comparison category helpers such as `std::is_gt`/`std::is_lt`/`std::is_eq`

## Control Flow
- Defines and drives `main()`, with `main()` acting as the entry point.
- Notable checks include: `!(str_0 == str_1)`; `!(str_0 == str_2)`; `!(str_0 == str_3)`; `!(str_1 == str_0)`.

## Dependencies
- Header dependencies: `<string>`, `<testsuite_hooks.h>`.

## Integration Points
- Integrates with the libstdc++ testsuite through `VERIFY`, so failures surface as harness assertion failures rather than custom diagnostics.
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- The runtime checks are example-based, so untested sizes, encodings, and iterator categories can still hide edge-case bugs.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-do run { target c++20 } }`.
- Primary pass condition is that every `VERIFY` check holds at runtime.
