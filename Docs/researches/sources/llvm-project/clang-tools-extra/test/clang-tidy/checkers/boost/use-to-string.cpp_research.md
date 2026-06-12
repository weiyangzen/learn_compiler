# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/boost/use-to-string.cpp

## Purpose
Tests `boost-use-to-string`, preferring `boost::lexical_cast<std::string>` or `boost::to_string` forms as configured for converting values to strings.

## Important APIs/Data Structures
Uses fake or declared string conversion functions, `boost::lexical_cast`, `std::to_string`, stream insertion patterns, and option-controlled replacement forms. Includes: `#include <string>`. Key macros include `#define my_to_string boost::lexical_cast<std::string>`. Representative declarations: `namespace boost {`; `template <typename T, typename V>`; `struct my_weird_type {};`; `void test_to_string1() {`; `void test_to_string2() {`.

## Control Flow
The file covers positive conversions, no-warning cases where conversion semantics are not simple, namespace qualification, templates or overloads, and expected fix-it output under the checker options present in RUN lines. The source has 161 lines, 37 CHECK directives, and 19 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained test declarations plus `%check_clang_tidy`; any includes are local or synthetic for the test harness. RUN lines: `RUN: %check_clang_tidy %s boost-use-to-string %t`

## Integration Points
Provides regression coverage for Boost modernization around string conversion idioms and fix-it text. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
String conversions are overload-sensitive; replacing stream or std calls can change formatting, ADL, or exception behavior if the matcher is too broad.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 18 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 37 total CHECK lines.
