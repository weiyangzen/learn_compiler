# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/basic_regex/assign/char/string.cc

## Purpose
This test validates how `std::basic_regex` accepts a new pattern after construction, either through `assign` or assignment operators, and whether grammar flags or exception guarantees are preserved. It is aimed at state transitions on the compiled regex object rather than at the matching algorithms themselves. It tracks `libstdc++/64584`.

## Important APIs/Data Structures
The exercised regex entry points are `basic_regex`, `regex_error`, `flags`, and `assign`. Important option or flag objects include `regex_constants::extended` and `regex_constants::icase`. The implementation surface comes in through `<string>`, `<regex>`, and `<testsuite_hooks.h>`.

## Control Flow
The main body is split across `test01()` and `test02()` before `main()` invokes them. Runtime success is expressed through 2 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes. A guarded `try`/`catch` path confirms that invalid regex operations fail with `std::regex_error` while preserving the documented postconditions.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<regex>` and `<testsuite_hooks.h>`. The grammar or option context is extended. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do run { target c++11 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
The file guards the compiled-regex object that every higher-level regex algorithm uses. If this contract drifts, downstream code will observe it through changed constructor selection, grammar flags, locale binding, or exception safety.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 2 `VERIFY` predicates to hold. Passing means the regression covered by `libstdc++/64584` remains fixed.
