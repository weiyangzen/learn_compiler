# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/ScopifyEnum.cpp

## Purpose

Provides a C++11 refactor that converts an unscoped enum definition and its references into a scoped enum.

## Important APIs and Data Structures

`ScopifyEnum`, `addClassKeywordToDeclarations()`, `scopifyEnumValues()`, `scopifyEnumValue()`, `getContentForFile()`, `addReplacementForReference()`, and the `Effect` edit map are the important APIs.

## Control Flow

`prepare()` accepts an unscoped enum definition under C++11. `apply()` seeds main-file content, adds `class` to declarations found through references, then rewrites enum constant declarations and references by stripping a common enum-name prefix or adding `Enum::` qualifiers.

## Dependencies

Depends on clangd `findReferences`, index lookups, protocol locations, `SourceCode` offset conversion, filesystem buffers, and clang tooling replacements.

## Integration Points

Integrates with cross-file clangd edits through `Effect::ApplyEdits`, not only main-file edits.

## Risks

Risk is semantic breakage from removed implicit integer conversion, incomplete reference results, already-qualified edge cases, prefix stripping assumptions, and stale external file buffers.

## Test and Build Signals

Signals are tweak tests with declarations, references, cross-file edits, prefix stripping, already-scoped references, and projects where generated scoped enum code recompiles.
