# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/abseil/no-internal-dependencies.cpp

## Purpose
This clang-tidy lit test validates the abseil-no-internal-dependencies checker behavior. It uses small Abseil-like declarations and CHECK annotations to assert diagnostics and fixes.

## Important APIs/Data Structures
- Includes: #include "absl/strings/internal-file.h", #include "absl/flags/internal-file.h", #include "absl/external-file.h"
- Namespaces covered: absl
- Key declarations: class FriendUsage, struct absl, class A, class B, class C
- Callable/tested functions or methods: DirectAcess, absl::strings_internal::InternalFunction, absl::strings_internal::InternalTemplateFunction<std::string>, OpeningNamespace, strings_internal::InternalFunction, CorrectUsage, absl::StringsFunction, MacroUse, USE_INTERNAL, USE_EXTERNAL, ... plus 1 more
- Preprocessor fixtures: #define USE_EXTERNAL(x) absl::strings_internal::Internal##x()


## Control Flow
- Lit executes 2 RUN command(s): %check_clang_tidy %s abseil-no-internal-dependencies %t,  -- -header-filter='' -- -I %S/Inputs; clang-tidy -checks='-*, abseil-no-internal-dependencies' -header-filter='.*' %s -- -I %S/Inputs 2>&1 | FileCheck %s
- FileCheck prefixes used: CHECK-NOT, CHECK, CHECK-MESSAGES
- The test flow is lit -> clang-tidy invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Source-level include dependencies are explicit in the include list above.
- Test tools and shell helpers: clang-tidy, FileCheck
- Uses the check_clang_tidy.py harness through the %check_clang_tidy lit substitution.
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-tidy test file.
- The RUN lines define the build/test contract and temporary-file layout.
- Inline CHECK annotations are the oracle for expected output, diagnostics, or rewritten source.
- CHECK-MESSAGES lines connect this source to clang-tidy diagnostic validation.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.
- FileCheck expectations are order- and spelling-sensitive; formatter or diagnostic wording changes can break the test without changing semantics.
- Line-relative checks make edits near declarations or diagnostics risky unless offsets are updated together.
- Macro expansion locations are an intentional edge case; edits can change source ranges observed by tooling.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- FileCheck prefixes present: CHECK-NOT, CHECK, CHECK-MESSAGES
- Expected clang-tidy signals include CHECK-MESSAGES/CHECK-NOTES diagnostics and CHECK-FIXES rewritten source validation.
- File size signal: 61 source line(s), useful for spotting accidental truncation in future edits.

