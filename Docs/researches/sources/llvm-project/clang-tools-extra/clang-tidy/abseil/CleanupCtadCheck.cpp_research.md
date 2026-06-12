# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/CleanupCtadCheck.cpp

## Purpose
`CleanupCtadCheck.cpp` implements the Abseil cleanup CTAD modernization check using clang Transformer rewrite rules.

## Important APIs/Data Structures
Important APIs are `cleanupCtadCheckImpl()`, `RewriteRuleWith<std::string>`, `makeRule()`, `changeTo()`, `node()`, `callArgs()`, and the `CleanupCtadCheck` constructor delegating to `TransformerClangTidyCheck`.

## Control Flow
The rewrite rule matches a single-declaration `DeclStmt` where an `auto` variable is initialized by a descendant call to `absl::MakeCleanup` with one argument. It replaces the `auto` type location with `absl::Cleanup` and replaces the `MakeCleanup(...)` call with its argument list, emitting a warning about preferring CTAD in C++17 and higher.

## Dependencies
It depends on `CleanupCtadCheck.h`, clang-tidy transformer utilities, Clang AST matchers, transformer range selectors, rewrite rules, and stencils.

## Integration Points
The check is registered by `AbseilTidyModule.cpp` as `abseil-cleanup-ctad` and built through the Abseil module CMake target.

## Risks
The matcher is intentionally narrow: it requires `auto`, a single declaration, and a one-argument `absl::MakeCleanup` call. The header gates the check to C++17. Transformer range selection must bind `auto_type_loc` and `make_cleanup_call` correctly or no fix is produced.

## Test/Build Signals
Test signals include diagnostics and fixes for `auto c = absl::MakeCleanup(lambda);`, no diagnostics below C++17, no changes for non-auto declarations or multi-declaration statements, and valid transformed code using `absl::Cleanup`.

