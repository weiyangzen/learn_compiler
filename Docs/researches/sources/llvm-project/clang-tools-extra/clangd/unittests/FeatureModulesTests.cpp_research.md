# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/FeatureModulesTests.cpp

## Purpose
This file tests direct feature-module integration points: modules can contribute tweaks used by `prepareTweak()`, and modules can observe and mutate diagnostics through AST listeners.

## Important APIs/Data Structures
- `FeatureModule` and `FeatureModuleSet`: local modules are added to a set used by clangd operations.
- `Tweak`: local `ModuleTweak` is contributed and selected by id.
- `prepareTweak()`: searches built-in and feature-module tweaks for a matching id and prepares it for a selection.
- `SelectionTree::createRight()` and `Tweak::Selection`: provide the selection context for tweak preparation.
- `FeatureModule::ASTListener` and `sawDiagnostic()`: hook used to alter emitted `clangd::Diag` objects.
- `TestTU`, `ParsedAST`, and `Annotations`: build ASTs and diagnostics from inline code.

## Control Flow
`ContributesTweak` defines a module that appends `ModuleTweak` in `contributeTweaks()`, adds it to a `FeatureModuleSet`, builds an empty AST, creates a selection tree, and calls `prepareTweak()` with the module set. The returned tweak id must match. `SuppressDiags` defines a module whose listener sets each diagnostic severity to `DiagnosticsEngine::Ignored`; it first proves the invalid code produces diagnostics without modules, then attaches the module set to `TestTU` and expects no diagnostics.

## Dependencies
The file includes `Annotations.h`, `FeatureModule.h`, `Selection.h`, `TestTU.h`, `refactor/Tweak.h`, `support/Logger.h`, Clang preprocessor options, LLVM `Error`, and GTest/GMock. It relies on clangd's test translation unit builder and tweak preparation pipeline.

## Integration Points
Feature modules are extension points for clangd behavior. These tests cover two key surfaces: refactoring/tweak registration and AST diagnostic listeners. They show `TestTU::FeatureModules` is passed into parsing and diagnostics and that `prepareTweak()` can use a caller-supplied module set.

## Risks
Module-provided diagnostics hooks can suppress or alter compiler diagnostics globally for a build, so ordering and severity semantics matter. Tweak contribution is id-based; collisions with built-in or other module tweaks would affect selection. The local `apply()` methods return errors because actual tweak application is outside this test's scope.

## Test/Build Signals
`FeatureModulesTest.ContributesTweak` signals that module tweak discovery works. `FeatureModulesTest.SuppressDiags` signals AST listener diagnostic mutation is honored by `TestTU` builds.
