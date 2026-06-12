# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/abseil/duration-comparison.cpp

## Purpose
This clang-tidy lit test validates the abseil-duration-comparison checker behavior. It uses small Abseil-like declarations and CHECK annotations to assert diagnostics and fixes.

## Important APIs/Data Structures
- Includes: #include "absl/time/time.h"
- Callable/tested functions or methods: f, absl::ToDoubleSeconds, absl::Seconds, absl::ZeroDuration, absl::ToDoubleMicroseconds, absl::ToDoubleMilliseconds, absl::ToDoubleNanoseconds, absl::ToDoubleMinutes, absl::ToDoubleHours, absl::ToInt64Microseconds, ... plus 10 more
- Preprocessor fixtures: #define VALUE_IF(v, e) v ? (e) : 0, #undef VALUE_IF, #define VALUE_IF_2(e) (e), #define VALUE_IF(v, e) v ? VALUE_IF_2(e) : VALUE_IF_2(0), #undef VALUE_IF_2, #define VALUE_IF(v, e, type) (v ? VALUE_IF_2(absl::To##type##Seconds(e)) : 0), #define VALUE_IF(v, e, type) (v ? (5 > VALUE_IF_2(absl::To##type##Seconds(e))) : 0), #define TODOUBLE(x) absl::ToDoubleSeconds(x), ... plus 3 more


## Control Flow
- Lit executes 1 RUN command(s): %check_clang_tidy %s abseil-duration-comparison %t -- -- -I%S/Inputs
- FileCheck prefixes used: CHECK-MESSAGES, CHECK-FIXES
- The test flow is lit -> clang-tidy invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Source-level include dependencies are explicit in the include list above.
- Uses the check_clang_tidy.py harness through the %check_clang_tidy lit substitution.
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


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
- File size signal: 166 source line(s), useful for spotting accidental truncation in future edits.

