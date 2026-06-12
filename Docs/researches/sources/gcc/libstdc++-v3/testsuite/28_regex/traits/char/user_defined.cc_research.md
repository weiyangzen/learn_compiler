# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/traits/char/user_defined.cc

## Purpose
This test targets `std::regex_traits` behavior for narrow-character data, including locale-sensitive classification, translation, collation lookups, or user-defined trait overrides. Its role is to keep the regex engine's character-policy layer conforming even when the matching engine itself is unchanged.

## Important APIs/Data Structures
The exercised regex entry points are `regex_match`, `basic_regex`, `regex_traits`, `translate`, `translate_nocase`, and `transform`. Local helper data types such as `MyRegexTraits` hold expected values or customize traits during the test. The implementation surface comes in through `<regex>`, `<string>`, and `<testsuite_hooks.h>`.

## Control Flow
The main body is split across `test01()` before `main()` invokes them. Runtime success is expressed through 27 `VERIFY` checks that inspect matches, captures, iterator state, or exception codes.

## Dependencies
It depends on `<regex>` plus the libstdc++ testsuite harness headers `<string>` and `<testsuite_hooks.h>`. The grammar or option context is basic. Build prerequisites are encoded by DejaGNU directives such as `// { dg-do run { target c++11 }` and `// { dg-timeout-factor 2 }`.

## Integration Points
The file sits at the seam between the regex engine and the locale/traits layer, so failures here usually indicate a mismatch between parser assumptions and character-policy hooks. That matters because higher-level algorithms inherit these semantics automatically.

## Risks
Coverage is intentionally narrow: each file targets a small grammar, type, or defect pattern, so unrelated engine paths can still regress without tripping this exact test.

## Test/Build Signals
The primary signal is `run` success under the DejaGNU directives attached to the file. At runtime the harness expects 27 `VERIFY` predicates to hold.
