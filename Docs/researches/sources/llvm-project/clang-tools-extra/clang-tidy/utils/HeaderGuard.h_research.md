# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/HeaderGuard.h

## Purpose
`HeaderGuard.h` declares `HeaderGuardCheck`, the abstract clang-tidy base class for project-specific header guard style checks.

## Important APIs/data structures
- `HeaderGuardCheck` derives from `ClangTidyCheck`.
- `registerPPCallbacks()` wires the implementation into preprocessing.
- `sanitizeHeaderGuard()`, `shouldSuggestEndifComment()`, `shouldFixHeaderGuard()`, `shouldSuggestToAddHeaderGuard()`, and `formatEndIf()` provide overridable policy.
- `getHeaderGuard()` is pure virtual and supplies the canonical guard string.

## Control flow
Derived classes instantiate the base and implement guard naming. The preprocessor callback implementation invokes these virtual methods when deciding diagnostics and fix-its.

## Dependencies
The header depends on `ClangTidyCheck` and preprocessor/source-manager types through the clang-tidy check interface.

## Integration points
Concrete modules can subclass this for LLVM, Google, or project-specific guard conventions while sharing guard detection and rewrite mechanics.

## Risks
Derived classes must return a valid guard name after sanitization and must keep policy hooks consistent; for example, changing endif formatting without changing comment suggestion policy can create surprising diagnostics.

## Test/build signals
Builds validate subclass compatibility. Tests should instantiate a concrete check and exercise overridden naming and policy decisions against header files.
