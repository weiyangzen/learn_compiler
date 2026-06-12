# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/make-unique-macros.cpp

## Purpose
This test verifies `modernize-make-unique` behavior when eligible code appears inside macro expansions and `IgnoreMacros` is set to `false`.

## Important APIs/Data Structures
- RUN uses C++14-or-later and configures `modernize-make-unique.IgnoreMacros: false`.
- Macro `DEFINE(...)` expands declarations and statements that include unique pointer construction/reset patterns.
- Fixture classes `Foo` and `Bar` plus template `g2` provide smart-pointer contexts.

## Control Flow
The test expands macro-wrapped code and expects diagnostics/fixes where the check is configured to inspect macros. It also validates that macro definitions themselves are preserved in fix output.

## Dependencies
It includes `<memory>` and uses clang-tidy macro source-location handling.

## Integration Points
This integrates make-unique with macro expansion analysis and the `IgnoreMacros` option.

## Risks
Fixing macro-expanded code can be unsafe if the replacement range points into a macro definition or expansion. This test ensures diagnostics happen only where the option permits and source rewrites remain stable.

## Test/Build Signals
Passing requires expected warnings/fixes under `IgnoreMacros: false`, with the macro definition unchanged.
