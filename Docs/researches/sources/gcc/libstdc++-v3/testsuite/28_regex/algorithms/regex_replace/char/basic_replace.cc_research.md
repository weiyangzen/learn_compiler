# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/algorithms/regex_replace/char/basic_replace.cc

## Purpose
This run-time regex_replace algorithm verifies replacement formatting, replacement flags, and capture expansion behavior for libstdc++ regular expressions. It exists to keep the user-facing `std::regex_replace` contract stable when substitutions, backreferences, or wide-character overloads are involved.

## Important APIs/Data Structures
The exercised regex entry points are `regex_replace`. Important option or flag objects include `regex_constants::format_no_copy` and `regex_constants::format_first_only`. The implementation surface comes in through `<regex>` and `<testsuite_hooks.h>`.

## Control Flow
The main body is split across `test01()` before `main()` invokes them. Runtime success is expressed through 3 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<testsuite_hooks.h>`. The grammar or option context is ECMAScript. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do run { target c++11 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
The test exercises the public `<regex>` API exactly as application code would, so it acts as a direct regression barrier for libstdc++'s front-door regex behavior. Its checks also complement parser-only or traits-only tests by validating the integrated end-to-end path.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 3 `VERIFY` predicates to hold.
