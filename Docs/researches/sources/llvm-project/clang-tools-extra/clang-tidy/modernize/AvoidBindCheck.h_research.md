# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/AvoidBindCheck.h

## Purpose
Declares the clang-tidy check that modernizes simple `std::bind` and `boost::bind` expressions into lambdas.

## Important APIs/data structures
`AvoidBindCheck` derives from `ClangTidyCheck`, overrides language support, option storage, matcher registration, and checking. Its only private state is `PermissiveParameterList`, which controls whether generated lambdas accept trailing `auto && ...` arguments.

## Control flow
The class is active only in C++14 or later because the implementation emits generic lambda parameters. Construction initializes options, `registerMatchers` finds bind calls, and `check` performs diagnostic/fix generation.

## Dependencies
Depends on `../ClangTidyCheck.h`. Implementation dependencies include AST matchers and lexer support.

## Integration points
Registered by the modernize module as `modernize-avoid-bind`; the option is persisted for clang-tidy configuration.

## Risks
The header's language gate must stay aligned with generated code. If future fixes use newer lambda syntax, this method must change.

## Test/build signals
Header-level build verifies virtual override signatures. Tests should exercise the `PermissiveParameterList` option and C++ standard gating.
