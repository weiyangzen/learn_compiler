# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/VirtualNearMissCheck.cpp

## Purpose
Implements detection of derived class methods whose names are edit-distance-near a base virtual method and whose signatures otherwise look override-compatible.

## Important APIs/data structures
Defines static/overloaded-operator matchers, override and covariance helpers, parameter comparison, base override cache lookups, and edit-distance threshold logic.

## Control flow
The matcher selects non-override, non-implicit, non-constructor/destructor/conversion/static/operator methods. `check()` iterates base classes and their virtual methods, skips methods already overridden by the derived class, compares names with edit distance 1, validates override-compatible return and parameter types, and emits a rename fix-it when not in template instantiations.

## Dependencies
Uses AST context type comparison, C++ inheritance paths, override metadata, lexer/source ranges, AST matchers, and DenseMap caches from the header.

## Integration points
Implements `VirtualNearMissCheck.h`; registration is outside the listed subset.

## Risks
Only direct bases are iterated in this file, edit distance threshold is fixed at 1, and covariance/access checks are intentionally limited compared with full Sema behavior.

## Test/build signals
Tests should cover typo names, exact overrides, covariant returns, access/ambiguity, templates, operators/destructors/conversions, and fix-it suppression for instantiations.
