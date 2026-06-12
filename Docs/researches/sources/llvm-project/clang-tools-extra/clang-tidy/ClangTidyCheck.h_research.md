# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyCheck.h

## Purpose
`ClangTidyCheck.h` defines the base class and option helpers that concrete clang-tidy checks implement against.

## Important APIs/Data Structures
Key structures are `OptionEnumMapping<T>`, `ClangTidyCheck`, and nested `OptionsView`. Important virtual hooks are `isLanguageVersionSupported()`, `registerPPCallbacks()`, `registerMatchers()`, `check()`, and `storeOptions()`. Utility APIs include diagnostic helpers, header/implementation extension accessors, current-file/language accessors, self-contained-diagnostic state, and typed option getters/storers for strings, bools, integers, optional integers, and enums.

## Control Flow
The intended control flow is construction per translation unit, optional language gating, PP callback registration, AST matcher registration, MatchFinder callback dispatch through private `run()`, then concrete `check()` work. Checks read options during construction or execution and write default/effective options during discovery.

## Dependencies
The header depends on Clang AST matchers, diagnostics, language options, `ClangTidyOptions`, `ClangTidyDiagnosticConsumer`, `FileExtensionsSet` through context access, and standard optional/type-trait utilities.

## Integration Points
Every clang-tidy check in modules such as Abseil derives from this API directly or via helper classes. The API integrates with `ClangTidyCheckFactories`, `MatchFinder`, `Preprocessor`, and `ClangTidyContext` diagnostics/options.

## Risks
Derived checks must provide the constructor signature expected by factories. `registerPPCallbacks()` receives both the real preprocessor and optional module-expanding preprocessor, so callback authors must choose correctly. Option enum support requires a mapping specialization; missing mappings fail at compile time.

## Test/Build Signals
Build signals are successful compilation of concrete checks and template option use. Behavioral tests usually verify language gating, matcher registration, diagnostics, fix-its, stored options, and option parsing errors.

