# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/basic_regex/imbue/string.cc

## Purpose
This basic_regex locale binding keeps the libstdc++ regex surface aligned with the standard's observable behavior. It concentrates on one narrow interface slice so regressions can be localized quickly. It tracks `libstdc++/64585`.

## Important APIs/Data Structures
The exercised regex entry points are `regex_search`, `basic_regex`, and `imbue`. The implementation surface comes in through `<string>`, `<regex>`, and `<testsuite_hooks.h>`.

## Control Flow
The main body is split across `test01()` before `main()` invokes them. Runtime success is expressed through 2 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<regex>` and `<testsuite_hooks.h>`. The grammar or option context is basic. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do run { target c++11 }` and `// { dg-timeout-factor 2 }`. Locale-aware cases also depend on the host providing the requested locale categories and character classification tables.

## Integration Points
The file guards the compiled-regex object that every higher-level regex algorithm uses. If this contract drifts, downstream code will observe it through changed constructor selection, grammar flags, locale binding, or exception safety.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 2 `VERIFY` predicates to hold. Passing means the regression covered by `libstdc++/64585` remains fixed.
