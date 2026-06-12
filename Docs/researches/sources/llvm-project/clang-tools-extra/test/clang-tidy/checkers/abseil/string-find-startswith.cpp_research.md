# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/abseil/string-find-startswith.cpp

## Purpose
This clang-tidy lit test validates the abseil-string-find-startswith checker behavior. It uses small Abseil-like declarations and CHECK annotations to assert diagnostics and fixes.

## Important APIs/Data Structures
- Includes: #include <string>
- Namespaces covered: std
- Key declarations: using size_t = decltype(sizeof(int));, struct cxx_string, struct basic_string, typedef basic_string global_string;
- Callable/tested functions or methods: decltype, find, rfind, basic_string, foo, bar, tests, absl::StartsWith, A_MACRO
- Preprocessor fixtures: #define A_MACRO(x, y) ((x) == (y))


## Control Flow
- Lit executes 4 RUN command(s): %check_clang_tidy -std=c++17 %s abseil-string-find-startswith %t -- \; -config="{CheckOptions: \; {abseil-string-find-startswith.StringLikeClasses: \; '::std::basic_string;::std::basic_string_view;::basic_string'}}"
- FileCheck prefixes used: CHECK-MESSAGES, CHECK-FIXES
- The test flow is lit -> clang-tidy invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Source-level include dependencies are explicit in the include list above.
- Uses the check_clang_tidy.py harness through the %check_clang_tidy lit substitution.


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-tidy test file.
- The RUN lines define the build/test contract and temporary-file layout.
- Inline CHECK annotations are the oracle for expected output, diagnostics, or rewritten source.
- CHECK-FIXES lines connect this source to clang-tidy automatic-fix validation.
- CHECK-MESSAGES lines connect this source to clang-tidy diagnostic validation.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.
- FileCheck expectations are order- and spelling-sensitive; formatter or diagnostic wording changes can break the test without changing semantics.
- Line-relative checks make edits near declarations or diagnostics risky unless offsets are updated together.
- Macro expansion locations are an intentional edge case; edits can change source ranges observed by tooling.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- FileCheck prefixes present: CHECK-MESSAGES, CHECK-FIXES
- Expected clang-tidy signals include CHECK-MESSAGES/CHECK-NOTES diagnostics and CHECK-FIXES rewritten source validation.
- File size signal: 102 source line(s), useful for spotting accidental truncation in future edits.

