# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/GoogleModuleTest.cpp

## Purpose
This unit test file covers two clang-tidy checks that historically sit behind Google-oriented module coverage: `misc::ExplicitConstructorCheck` behavior around `explicit` constructors, and `readability::GlobalNamesInHeadersCheck` behavior around global `using` declarations/directives in headers. A TODO notes the cross-module dependency and suggests eventual replacement with normal lit tests.

## Important APIs/data structures
- Uses `ClangTidyTest.h` helpers such as `runCheckOnCode` and `EXPECT_NO_CHANGES` to exercise checks without a full driver invocation.
- Tests `ExplicitConstructorCheck` from `misc/ExplicitConstructorCheck.h` and `GlobalNamesInHeadersCheck` from `google/GlobalNamesInHeadersCheck.h` via the `readability` namespace name used in the fixture.
- `GlobalNamesInHeadersCheckTest` is a small `::testing::Test` fixture that collects `std::vector<ClangTidyError>` and synthesizes command-line args.

## Control flow
- Explicit-constructor tests feed short class declarations into the check and compare fixed source text.
- The global-names fixture prepends a synthetic header defining `std::string` and `SOME_MACRO`, chooses `-xc++-header` for non-`.cpp` filenames, runs the check, and maps the presence of exactly one expected diagnostic to `true`.
- Header cases expect diagnostics for global `using`; `.cpp`, namespace-local, macro-expanded, and anonymous-namespace cases are expected to pass.

## Dependencies
- Depends on clang-tidy test harness types, GoogleTest, and check implementations from the `misc`, `google`, and `readability` check areas.
- The test assumes clang-tidy diagnostics and fix-its are stable for constructor explicitness and header-global using detection.

## Integration points
- Integrated into clang-tidy unit tests through GoogleTest `TEST` and `TEST_F` entries.
- Exercises check registration and fix application through `runCheckOnCode`, not through clang-tidy module discovery.

## Risks
- The file intentionally crosses module boundaries; moving or renaming checks can break includes even when behavior is unchanged.
- Assertions inside the fixture assume exactly one diagnostic for invalid header-global using cases, so new secondary notes would require updates.
- Macro and filename handling are core edge cases; regressions can silently alter when the fixture passes `-xc++-header`.

## Test/build signals
- Build signal: the clang-tidy unittest target must compile this file with the referenced check headers available.
- Runtime signal: all GoogleTest cases pass and fixed source strings match exactly, including whitespace around removed `explicit` tokens.
