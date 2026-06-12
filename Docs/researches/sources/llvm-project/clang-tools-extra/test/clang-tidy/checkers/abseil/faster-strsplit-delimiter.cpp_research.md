# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/abseil/faster-strsplit-delimiter.cpp

## Purpose
This clang-tidy lit test validates the abseil-faster-strsplit-delimiter checker behavior. It uses small Abseil-like declarations and CHECK annotations to assert diagnostics and fixes.

## Important APIs/Data Structures
- Namespaces covered: absl, strings_internal
- Key declarations: class string_view, struct Splitter, struct MaxSplitsImpl, class ByAnyChar
- Callable/tested functions or methods: string_view, MaxSplitsImpl, StrSplit, ByAnyChar, MaxSplits, SplitDelimiters, absl::StrSplit, absl::MaxSplits, Macro, MACRO, ... plus 4 more
- Preprocessor fixtures: #define MACRO(str) absl::StrSplit("ABC", str)


## Control Flow
- Lit executes 1 RUN command(s): %check_clang_tidy -std=c++11-or-later %s abseil-faster-strsplit-delimiter %t
- FileCheck prefixes used: CHECK-MESSAGES, CHECK-FIXES
- The test flow is lit -> clang-tidy invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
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
- File size signal: 124 source line(s), useful for spotting accidental truncation in future edits.

