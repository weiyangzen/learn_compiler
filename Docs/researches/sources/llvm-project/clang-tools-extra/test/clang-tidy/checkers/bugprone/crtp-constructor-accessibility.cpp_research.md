# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/crtp-constructor-accessibility.cpp

## Purpose
This file tests `bugprone-crtp-constructor-accessibility`, which enforces that CRTP base constructors are not publicly or generally inheritably constructible and that the derived type is friended when needed.

## Important APIs/Data Structures
Each namespace defines a CRTP template and derived class variant. Cases cover implicit constructors, private but unfriended constructors, public/protected constructors, structs, multiple CRTP bases, multiple derived classes, multi-parameter templates, template-derived classes, explicit friends, unsupported variadics, and deleted copy/move constructors.

## Control Flow
The test is declaration-driven. Instantiation in selected namespaces forces analysis of template-derived CRTP patterns.

## Dependencies
It uses `%check_clang_tidy` in C++11-or-later mode with `-fno-delayed-template-parsing`.

## Integration Points
The test integrates with template base detection, constructor access analysis, friend declaration discovery, and fix-it generation that inserts `private:` and `friend T;`.

## Risks
The checker must infer the correct template parameter that represents the derived class. Multiple derived classes and existing friend declarations are especially easy to mishandle.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy -std=c++11-or-later %s bugprone-crtp-constructor-accessibility %t`. `CHECK-FIXES` lines verify access-specifier and friend insertion.
