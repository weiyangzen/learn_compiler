# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/avoid-setjmp-longjmp.cpp

## Purpose
This test verifies that `modernize-avoid-setjmp-longjmp` diagnoses calls to `setjmp` and `longjmp` and suggests exception handling instead.

## Important APIs/Data Structures
- A local `jmp_buf` typedef, `__setjmpimpl`, `setjmp` macro, and `longjmp` declaration model the C API.
- `namespace std` re-exports `jmp_buf` and `longjmp` to test qualified standard namespace calls.
- `CHECK-MESSAGES` checks diagnostics for `std::longjmp`, `::longjmp`, unqualified `longjmp`, and macro-expanded `setjmp`.

## Control Flow
The test defines the jump API shims, creates a static environment, and calls the APIs in `g()` and `f()`. The clang-tidy check must recognize both direct function calls and macro-mediated `setjmp` usage.

## Dependencies
The file has no real header dependency; it creates local declarations to keep the test hermetic. It depends on `%check_clang_tidy` and the clang-tidy check under test.

## Integration Points
This integrates the check with name lookup across global and `std` namespaces and with macro expansion for `setjmp`. It also validates diagnostic source locations for qualified and unqualified calls.

## Risks
A regression could miss macro-expanded `setjmp`, miss `std::longjmp`, or warn at the wrong call location. Because the API is often macro-defined, source-location handling is the main risk.

## Test/Build Signals
The RUN line is `%check_clang_tidy %s modernize-avoid-setjmp-longjmp %t`. Passing requires four warnings at the annotated call sites.
