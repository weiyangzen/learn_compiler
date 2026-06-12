# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/PointerArithmeticOnPolymorphicObjectCheck.cpp

## Purpose
Implements detection of pointer arithmetic on pointers to polymorphic, non-final object types where array-style arithmetic can step through objects with incompatible dynamic layouts.

## Important APIs/Data Structures
Defines local matchers `isAbstract` and `isPolymorphic`. Option `IgnoreInheritedVirtualFunctions` selects whether inherited-only virtual functions count. Bindings include `pointer` and `pointee`.

## Control Flow
The constructor reads the option, `storeOptions` persists it, `registerMatchers` builds pointer-type matchers for polymorphic pointees and then finds unary increment/decrement or binary pointer arithmetic. `check` emits a diagnostic naming the pointee type.

## Dependencies
Depends on `ASTContext` and `ASTMatchFinder`. It uses CXX record properties, pointer expressions, unary and binary operators, and option storage.

## Integration Points
Integrated as a C++ AST check with `TK_IgnoreUnlessSpelledInSource` traversal and a C++ language gate. It gives projects an option for inherited virtual functions.

## Risks
The model is type based and cannot know whether the pointer actually points to an array of homogeneous dynamic objects. The inherited-virtual option changes sensitivity and can hide or reveal many cases.

## Test/Build Signals
Tests should cover polymorphic/non-polymorphic/final/abstract types, inherited virtuals with option true/false, `p++`, `p + n`, `p += n`, arrays, casts, and traversal of spelled source. Build signals include CXXRecordDecl property APIs.
