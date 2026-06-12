# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/SpecialMembers.cpp

## Purpose

Implements a refactor that declares missing copy/move special members for a selected C++ record.

## Important APIs and Data Structures

`buildSpecialMemberDeclarations()`, `SpecialMembers`, `Members`, `InsertionPoint::insertDecl()`, and `Sema::SpecialMemberOverloadResult` are the key pieces.

## Control Flow

`prepare()` identifies a C++ record and asks sema which copy/move constructors and assignment operators are needed. `apply()` builds defaulted or deleted declarations and inserts them at an appropriate public insertion point using local declaration anchors.

## Dependencies

Depends on `ParsedAST`, clang CXX declarations, clang sema special-member analysis, clangd insertion-point helpers, and tooling replacements.

## Integration Points

Registered as a clangd refactor tweak and surfaces generated declarations as a main-file edit.

## Risks

Correctness depends on sema's special-member classification and on insertion-point selection. Generated declarations may change ABI or overload resolution if applied without reviewing class intent.

## Test and Build Signals

Signals are tweak tests for classes with copy-only, move-only, deleted, defaulted, public/private section, and existing member combinations.
