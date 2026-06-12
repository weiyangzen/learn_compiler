# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExternalASTSourceCallbacks.h

## Purpose

`ClangExternalASTSourceCallbacks.h` declares LLDB's `clang::ExternalASTSource` implementation for Clang type systems. It lets Clang lazily ask LLDB to complete declarations, compute layouts, and identify modules while parsing expressions.

## Important APIs and Data Structures

- `ClangExternalASTSourceCallbacks` derives from `clang::ExternalASTSource`.
- LLVM RTTI is provided through `ID`, `isA`, and `classof`.
- Overrides include lexical lookup, visible lookup, tag/Objective-C completion, record layout, module descriptor lookup, and module lookup by ID.
- `m_ast` references the owning `TypeSystemClang`; `m_modules` and `m_ids` map modules to optional Clang module IDs.

## Control flow

Clang invokes this object when an AST node needs external information. The object delegates semantic work to `TypeSystemClang` and keeps lightweight module lookup tables for Clang's external source descriptor APIs.

## Dependencies

The header depends on `TypeSystemClang`, Clang `ExternalASTSource`, Clang module/source descriptor declarations, LLVM containers, and `std::optional`.

## Integration points

This type is part of the lazy AST/type completion path used by expression parsing, module imports, and imported debug-info declarations. It sits between Clang's Sema/AST machinery and LLDB's target-derived type system.

## Risks

The class stores raw `clang::Module *` pointers and a non-owning `TypeSystemClang &`, so lifetime must be owned externally. Module IDs are one-based, making zero the implicit invalid value.

## Test/Build Signals

Build signals include matching Clang virtual method signatures. Runtime signals include lazy type completion, Objective-C interface completion, successful record layout requests, and module descriptor lookup not crashing on invalid IDs.
