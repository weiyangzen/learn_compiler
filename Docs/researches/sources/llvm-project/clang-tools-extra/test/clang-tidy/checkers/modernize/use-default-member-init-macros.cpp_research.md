# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-default-member-init-macros.cpp

## Purpose
This file tests `modernize-use-default-member-init` when macro handling is enabled with `IgnoreMacros: false`. It verifies that diagnostics can be emitted for macro-generated and ordinary constructor initializers.

## Important APIs/Data Structures
The file defines `MACRO()` that expands to a struct with member `P` initialized in a constructor, then defines ordinary `S2` with the same pattern. The key option is `modernize-use-default-member-init.IgnoreMacros: false`.

## Control Flow
The checker runs once with macro ignoring disabled. It expects a warning for the macro expansion call and another warning for the direct source declaration, while fixes are limited by what can be safely rewritten through macro expansions.

## Dependencies
The file is self-contained and depends on preprocessor expansion locations plus the default-member-init checker.

## Integration Points
It integrates member-initializer analysis with macro expansion diagnostics and the checker option that controls whether macro-origin code is considered.

## Risks
Macro-origin rewrites can be unsafe or impossible when the written tokens do not map cleanly to the expansion. The checker must report useful diagnostics without corrupting macro definitions or call sites.

## Test/Build Signals
The `RUN` line configures `modernize-use-default-member-init.IgnoreMacros: false`. Passing requires the expected macro and non-macro warnings.
