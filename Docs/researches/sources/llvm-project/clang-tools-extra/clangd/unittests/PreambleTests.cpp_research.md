# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/PreambleTests.cpp

## Purpose
This file tests clangd's preamble patching machinery. It verifies detection and patching of changed includes/macros, preservation of include structures, macro lookup and references through patches, location translation, modified preamble bounds, diagnostic remapping, pragma mark handling, and patch file entry discovery.

## Important APIs/Data Structures
- `PreamblePatch::createFullPatch()` and `PreamblePatch::createMacroPatch()` create patch text from baseline preamble plus modified main file.
- `PreamblePatch::apply()`, `text()`, `preambleIncludes()`, `modifiedBounds()`, and `getPatchEntry()` are inspected.
- `buildPreamble()`, `ParsedAST::build()`, `buildCompilerInvocation()`, and `prepareCompilerInstance()` drive baseline and patched builds.
- `IncludeStructure`, `Inclusion`, `Diag`, `Note`, `ReferencesResult::Reference`, and pragma mark records are asserted through local matchers.
- Helpers `collectPatchedIncludes()`, `createPatchedAST()`, and `getPreamblePatch()` abstract repeated setup.
- `locateMacroAt()`, `findReferences()`, `getHover()`, and `translatePreamblePatchLocation()` are integration APIs under test.

## Control Flow
The include tests build an empty or stale preamble, patch modified source, run preprocessing, and assert only newly relevant preamble includes appear. Macro tests inspect generated `#undef`, `#line`, and `#define` patch text and verify macro references and hover definitions still point to the edited main file. Diagnostic tests build patched ASTs under changed line layouts and compare diagnostic/note ranges to annotations. Later tests verify pragma marks and macro names survive patching and that patch file entries only exist when a real patch is used.

## Dependencies
The file depends on clangd compiler/config/diagnostics/header/hover/preamble/source/test/xrefs APIs, Clang source manager, format, frontend and precompiled preamble APIs, LLVM memory buffer/VFS/testing utilities, and gtest/gmock.

## Integration Points
Preamble patching is a performance-critical feature that lets clangd reuse stale preambles while reflecting edits in the preamble region. This file connects preamble reuse with AST building, macro navigation, hover, references, include-cleaner diagnostics, pragma marks, and source-location translation.

## Risks
- Patch text and `#line` behavior are exact and highly sensitive to lexer/source-manager details.
- Diagnostic translation must avoid stale or orphaned diagnostics while preserving real notes; incorrect mapping can produce misleading editor diagnostics.
- Macro deletion and redefinition cases deliberately rely on fallback semantics that can be fragile.
- Include patching must avoid accidentally treating disabled-region or deleted includes as active preamble includes.

## Test/Build Signals
Passing tests signal that edited preamble regions are represented accurately enough for parsing, navigation, diagnostics, and include/macro metadata without rebuilding the full preamble. Failures commonly expose location translation or stale-state bugs.
