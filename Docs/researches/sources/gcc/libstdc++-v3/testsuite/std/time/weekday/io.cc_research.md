# Research: sources/gcc/libstdc++-v3/testsuite/std/time/weekday/io.cc

## Purpose
This runtime libstdc++ testsuite file targets `std::chrono::weekday`. It covers stream insertion, locale-aware formatting, chrono-format specifiers, and parsing back into a weekday. Observable behavior is checked with 49 `VERIFY` assertions.

## Important APIs/Data Structures
- Primary surface used here: `std::chrono`, `std::chrono::parse`, `std::format`, `std::chrono::weekday`, `std::chrono::Monday`, `std::string_view`.
- The file relies mostly on standard-library entities and test harness helpers, with little or no custom local scaffolding.
- Assertion style: 0 `static_assert` check(s), 49 `VERIFY` check(s), 0 expected error marker(s), and 0 expected warning marker(s) detected in the source.

## Control Flow
- Execution enters `main` and then exercises `test_ostream`, `test_format`, `test_parse` in source order.
- The scenario includes 2 explicit loop construct(s), typically to walk ranges, retry transitions, or stress the API repeatedly.
- The test has explicit exception-handling branches and treats a thrown library exception as part of the expected control path.
- Stream objects are reused across subcases, so stream state (`good`, `fail`, `eof`) is part of the observable control flow.

## Dependencies
- Headers: `<chrono>`, `<sstream>`, `<testsuite_hooks.h>`.
- DejaGNU/build directives: `{ dg-do run { target c++20 } }`; `{ dg-require-namedlocale "fr_FR.ISO8859-15" }`; `{ dg-timeout-factor 2 }`.

## Integration Points
- Uses the libstdc++ testsuite hook layer, primarily `VERIFY`, for behavioral assertions.
- Exercises the chrono-formatting pipeline rather than plain arithmetic alone, connecting the calendar types to the formatting subsystem.

## Risks
- Locale-sensitive expectations depend on host locale installation and encoding support, which can fail before the library logic is exercised.
- Calendar boundary tests are good at catching off-by-one errors, but compile-only variants may miss runtime formatting and exception regressions.

## Test/Build Signals
- Mode: `runtime`.
- Runtime signals: 49 `VERIFY` assertion(s).
- Environment gate: requires the named locale requested by the test.
