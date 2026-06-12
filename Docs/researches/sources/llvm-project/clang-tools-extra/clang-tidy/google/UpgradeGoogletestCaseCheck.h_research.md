# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/UpgradeGoogletestCaseCheck.h

## Purpose
Declares the clang-tidy check class for upgrading deprecated GoogleTest `case` APIs to `suite` APIs.

## Important APIs/Data Structures
The exported API is `UpgradeGoogletestCaseCheck`, derived from `ClangTidyCheck`. It overrides C++ language gating, matcher registration, preprocessor callback registration, and `check()`. The only private data member is `llvm::DenseSet<SourceLocation> MatchedTemplateLocations`.

## Control Flow
The header itself has no runtime flow, but it defines the class contract used by the implementation: register preprocessor callbacks, register AST matchers, then process bound matches. The template-location set supports the implementation's two-pass handling of templates and instantiations.

## Dependencies
Depends on the shared clang-tidy base header and forward declarations/types available through that include, including `LangOptions`, `SourceManager`, `Preprocessor`, and AST matcher result types.

## Integration Points
Included by the implementation file and by module registration code that instantiates the check factory. Its namespace `clang::tidy::google` determines the module-level registration scope.

## Risks
The public interface is narrow, but changing the data member semantics would affect template-instantiation diagnostic suppression. Removing `registerPPCallbacks` would drop macro coverage even if AST behavior still compiled.

## Test/Build Signals
The header is built whenever the Google clang-tidy module builds. Tests should indirectly exercise it by enabling the check for C++ inputs and verifying that both AST and preprocessor callbacks are active.
