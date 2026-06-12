# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/TransformerClangTidyCheckTest.cpp

## Purpose
This file tests `TransformerClangTidyCheck`, the adapter between clang-transformer rewrite rules and clang-tidy diagnostics/fix-its. It validates diagnostics, notes, macro handling, language/config gating, include insertion, and include sorting options.

## Important APIs/data structures
- `IfInverterCheck`, `IntLitCheck`, `BinOpCheck`, `NeedsObjCCheck`, `ConfigurableCheck`, and include-oriented checks derive from `TransformerClangTidyCheck`.
- Rewrite rules use transformer constructs such as matchers, edit generators, diagnostic messages, notes, and include edits.
- Include tests use `IncludeFormat` template parameters for quoted and angled include insertions.

## Control flow
- Basic tests apply transformer rewrites through clang-tidy and compare resulting code/diagnostics.
- Diagnostic tests check message escaping, generated notes, and empty replacement handling.
- Macro tests validate behavior when multiple changes or matches originate in macro expansions.
- Gating tests disable checks by language or configuration.
- Include tests add quoted/angled includes and verify local/global include-sort style options.

## Dependencies
- Depends on clang-tidy transformer support, clang AST matchers, clang-transformer rewrite APIs, clang-tidy options/test harnesses, and GoogleTest.
- Include insertion behavior depends on the same sorting infrastructure used by clang-tidy include helpers.

## Integration points
- This is direct adapter coverage for authors implementing clang-tidy checks with transformer rules.
- It connects transformer diagnostics and edits to clang-tidy error reporting, option storage, language options, and include management.

## Risks
- Macro expansion edits are easy to duplicate or misplace; the tests target known high-risk cases.
- Diagnostic text escaping and note attachment affect user-facing output and tooling consumers.
- Include sorting can be controlled by local and global options, so precedence must remain stable.

## Test/build signals
- Build signal: transformer and clang-tidy support libraries compile and link into the unit target.
- Runtime signal: transformed source, diagnostic messages, note behavior, macro behavior, disabled-check behavior, and include order all match expectations.
