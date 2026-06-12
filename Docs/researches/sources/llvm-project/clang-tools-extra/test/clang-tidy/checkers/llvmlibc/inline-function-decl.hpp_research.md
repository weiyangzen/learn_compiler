# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvmlibc/inline-function-decl.hpp

## Purpose
This clang-tidy regression input records the expected behavior of llvmlibc-inline-function-decl for the constructs in this source file.

## Important APIs/Data Structures
- Checker under test: `llvmlibc-inline-function-decl`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `__llvm_libc`, `issue_62746`.
- Types modeled: `MyClass`, `NoTemplate`, `SimpleTemplate`, `VariadicTemplate`, `HasMemberAndTemplate`, `HasMemberAndExplicitDefault`.
- Macros modeled: `LLVM_CLANG_TOOLS_EXTRA_TEST_CLANG_TIDY_CHECKERS_LLVMLIBC_INLINEFUNCTIONDECL_H`, `LIBC_INLINE`.
- Callable declarations/examples include: `addi`, `addl`, `addll`, `addul`, `MyClass`, `int`, `operator==`, `getVal`, `setVal`, `addInt`, `mulInt`, `lambda`.
- Expected diagnostics are encoded with 38 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 23 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:1: warning: 'addll' must be tagged with the LIBC_INLINE macro; the macro should be placed at the beginning of the declaration [llvmlibc-inline-funct...`
- `CHECK-FIXES: LIBC_INLINE constexpr long long addll(long long a, long long b) {`
- `CHECK-MESSAGES: :[[@LINE-1]]:1: warning: 'addul' must be tagged with the LIBC_INLINE macro; the macro should be placed at the beginning of the declaration [llvmlibc-inline-funct...`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvmlibc-inline-function-decl`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvmlibc-inline-function-decl %t`.
- FileCheck signal includes 38 diagnostic marker(s), 23 fix marker(s).
- Local size signal: 307 source line(s).
