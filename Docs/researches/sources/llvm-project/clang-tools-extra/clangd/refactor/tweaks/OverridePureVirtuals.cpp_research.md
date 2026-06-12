# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/OverridePureVirtuals.cpp

## Purpose

Implements the clangd tweak that inserts overriding stubs for inherited pure virtual methods so an abstract derived class can be made concrete from an editor code action.

## Important APIs and Data Structures

`OverridePureVirtuals`, `removePureVirtualSyntax()`, `getAllUniquePureVirtualsFromBaseHierarchy()`, `getImplementedOrOverriddenCanonicals()`, `getSpecifierLocations()`, and `generateOverrideString()` are the central pieces. Data is grouped in `MissingMethodsByAccess` and `AccessSpecifierLocations`, keyed by `AccessSpecifier`.

## Control Flow

`prepare()` accepts a selected C++ record definition only when it is abstract and has an abstract base. `collectMissingPureVirtuals()` walks base definitions, removes already-overridden canonicals, and groups remaining methods by their original access. `apply()` formats method declarations, inserts into existing access sections when possible, and appends new sections otherwise.

## Dependencies

Depends on clang AST C++ declarations, clangd selection/tweak infrastructure, clangd token lexing for declaration surgery, and `tooling::Replacement` for edits.

## Integration Points

Registered through `REGISTER_TWEAK`, exposed as a quick fix, and integrated with clangd edit application through `Effect::mainFileEdit`.

## Risks

Signature reconstruction is token/string based and can be sensitive to default arguments, trailing returns, macros, attributes, or formatting. The generated `static_assert(false, ...)` intentionally keeps code uncompilable until the user fills in implementations.

## Test and Build Signals

Signals are clangd tweak unit tests covering inheritance, access sections, existing overrides, and compile checks that generated replacements are valid for supported method signatures.
