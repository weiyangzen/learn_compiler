# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvmlibc/callee-namespace.cpp

## Purpose
This clang-tidy regression input records the expected behavior of llvmlibc-callee-namespace for the constructs in this source file.

## Important APIs/Data Structures
- Checker under test: `llvmlibc-callee-namespace`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `OTHER_MACRO_NAMESPACE`, `__llvm_libc`, `LIBC_NAMESPACE`, `nested`, `for`, `defined`.
- Types modeled: `libc_api_struct`, `global_struct`.
- Macros modeled: `OTHER_MACRO_NAMESPACE`, `LIBC_NAMESPACE`.
- Callable declarations/examples include: `wrong_name_macro_func`, `right_name_no_macro_func`, `nested_func`, `libc_api_func`, `operator`, `malloc`, `Test`.
- Expected diagnostics are encoded with 11 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:3: warning: 'libc_api_func' must resolve to a function declared within the namespace defined by the 'LIBC_NAMESPACE' macro`
- `CHECK-MESSAGES: :25:6: note: resolves to this declaration`
- `CHECK-MESSAGES: :[[@LINE-2]]:26: warning: 'libc_api_func' must resolve to a function declared within the namespace defined by the 'LIBC_NAMESPACE' macro`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Uses the llvmlibc `LIBC_NAMESPACE` convention as part of the tested contract.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvmlibc-callee-namespace`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Note output is part of the integration contract, usually tying a warning to a declaration or source expression.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvmlibc-callee-namespace %t`.
- FileCheck signal includes 11 diagnostic marker(s), 6 note-related marker(s).
- Local size signal: 86 source line(s).
