# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/MacroUsageCheck.h

## Purpose
Declares the C++11 preprocessor callback check for problematic macro definitions.

## Important APIs/data structures
Stores `AllowedRegexp`, `CheckCapsOnly`, and `IgnoreCommandLineMacros`; overrides option storage and PP callback registration; exposes `warnMacro` and `warnNaming` for callbacks.

## Control flow
Construction initializes macro policy options that the callback object receives during preprocessor registration.

## Dependencies
Depends on clang-tidy base APIs, `MacroInfo`, and string storage.

## Integration points
Included by implementation and CppCoreGuidelines module registration.

## Risks
Callback methods are public for the helper; option defaults directly affect warning volume across codebases.

## Test/build signals
Tests should verify PP callback diagnostics and option serialization.

## Additional scope note
Unlike AST-only checks, this header exposes direct warning methods used by preprocessor callbacks, making macro diagnostics part of the class API rather than only `check()` callbacks.
