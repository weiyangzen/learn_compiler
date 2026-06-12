# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/abseil/string-find-str-contains.cpp

## Purpose
Exercises the `abseil-string-find-str-contains` clang-tidy check, proving that comparisons of `find(...)` results against `npos` are diagnosed and rewritten to `absl::StrContains` or `!absl::StrContains`.

## Important APIs/Data Structures
Defines lightweight stand-ins for `std::basic_string`, `std::basic_string_view`, and `absl::string_view`, including `find` overloads and `npos`. Helper functions return or consume these string-like types so the matcher sees literals, variables, calls, and nested call expressions. Key macros include `#define FOO(a, b, c, d) ((a).find(b) == std::string::npos ? (c) : (d))`. Representative declarations: `using size_t = decltype(sizeof(int));`; `namespace std {`; `template <typename C>`; `class basic_string {`; `int find(basic_string s, int pos = 0);`.

## Control Flow
The test walks through basic equality and inequality comparisons, reversed operand order, mismatched `npos` owners, complex haystack and needle subexpressions, string literal and pointer needles, explicit position or length arguments, unsupported char searches, macro boundaries, and expressions that should not be transformed. The source has 309 lines, 72 CHECK directives, and 36 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained C++ mock types; no real Abseil header is included. The only integration dependency is the lit `%check_clang_tidy` harness for the named check. RUN lines: `RUN: %check_clang_tidy %s abseil-string-find-str-contains %t --`

## Integration Points
Validates AST matching and fix-it generation for string containment modernization in clang-tidy's Abseil module. It also documents a matcher limitation around reference overloads in the file-level FIXME. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Fixes are sensitive to source ranges for member-call receivers, negation placement, argument order, and macro-expanded expressions. The fake string API may hide behavior that real standard library overload sets expose.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 36 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 72 total CHECK lines.
