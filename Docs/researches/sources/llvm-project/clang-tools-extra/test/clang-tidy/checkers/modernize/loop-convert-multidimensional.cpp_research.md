# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-multidimensional.cpp

## Purpose
This test verifies `modernize-loop-convert` behavior for nested containers and multidimensional access patterns.

## Important APIs/Data Structures
- Local template `Vector<T>` models vector-like containers with iterators and subscript access.
- `TestArrayOfVector`, `TestVectorOfVector`, `testVectorOfVectorOfVector`, and `testVectorOfVectorIterator` provide nested array/vector scenarios.
- `copyArg` provides a neutral use of selected elements.

## Control Flow
The test converts loops over arrays of vectors, vectors of vectors, and deeper nested structures. It verifies that generated range variables preserve the correct level of indirection and do not flatten or over-convert nested element access.

## Dependencies
The file is self-contained and uses `%check_clang_tidy %s modernize-loop-convert %t`.

## Integration Points
It integrates loop-convert with nested subscript rewriting, iterator types nested inside templates, and range variable type inference for container elements that are themselves containers.

## Risks
Risks include converting the wrong loop level, losing references to inner containers, or producing invalid element expressions after replacing multidimensional indexing.

## Test/Build Signals
Passing requires expected warnings and fix-its for multidimensional loops under the normal clang-tidy test harness.
