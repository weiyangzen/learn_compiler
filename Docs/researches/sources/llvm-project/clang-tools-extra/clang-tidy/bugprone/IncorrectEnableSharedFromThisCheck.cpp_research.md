# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/IncorrectEnableSharedFromThisCheck.cpp

## Purpose
Implements detection of classes that inherit from `std::enable_shared_from_this` non-publicly, including indirect patterns where a base class already uses it. Non-public inheritance makes `shared_from_this` usage fail its intended contract.

## Important APIs/Data Structures
The matcher binds `enable_rec`, `base_rec`, `base`, and `derived`. The diagnostic creates a replacement or insertion around the base specifier to make inheritance public when a source fix is straightforward.

## Control Flow
`registerMatchers` finds C++ records with a base path to `std::enable_shared_from_this` through a non-public base specifier. `check` decides whether the problematic base is the direct enable_shared_from_this specialization or an intermediate base, computes access-specifier source ranges, and emits a warning with a conditional fix-it.

## Dependencies
Depends on the local header, `ASTContext`, `DeclCXX`, and `ASTMatchFinder`. It uses `CXXRecordDecl`, `CXXBaseSpecifier`, access specifiers, and `CharSourceRange`.

## Integration Points
Integrated as a C++11-or-later AST check over class declarations and standard-library type names. It produces fix-its that alter base-class access syntax.

## Risks
Risk is highest around implicit class-private inheritance, omitted access specifiers, macros, and indirect base hierarchies where automatically changing access could be broader than intended. Standard-library name matching must distinguish the actual template from similarly named user types.

## Test/Build Signals
Tests should cover `class` versus `struct`, direct and indirect inheritance, already-public bases, protected/private bases, explicit and implicit access specifiers, macro bases, and fix-it text. Build signals include CXX base-specifier API stability.
