# Research: sources/llvm-project/lldb/include/lldb/Expression/ExpressionTypeSystemHelper.h

## Purpose
Provides a polymorphic, LLVM-RTTI-enabled base helper that expressions can pass to parsers for type-system-specific data.

## Important APIs/Data Structures
`ExpressionTypeSystemHelper` derives from `llvm::RTTIExtends<..., llvm::RTTIRoot>`, declares static `ID`, and has a virtual destructor.

## Control Flow
An `Expression` returns this helper through `GetTypeSystemHelper`; concrete parsers use LLVM `dyn_cast`/RTTI to recover the language-specific subclass.

## Dependencies
Uses LLVM casting and extensible RTTI support.

## Integration Points
Connects language-neutral `Expression` interfaces to Clang/Swift/type-system-specific parser helpers.

## Risks
Incorrect RTTI IDs or casts will make parsers miss required helper data. The base class intentionally carries no fallback behavior.

## Test/Build Signals
Tests should instantiate subclass helpers and verify successful `dyn_cast` through the base interface.
