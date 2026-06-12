# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/make-unique-inaccessible-ctors.cpp

## Purpose
This test verifies `modernize-make-unique` behavior for aggregate/list initialization when copy or move constructors are inaccessible or deleted, with different expectations for C++14/17 and C++20-or-later.

## Important APIs/Data Structures
- RUN lines use `-std=c++14,c++17` with `CXX_14_17=1` and `-std=c++20-or-later` with `CXX_20=1`.
- Fixture structs include `NoCopyMoveCtor`, `NoCopyMoveCtorVisible`, `OnlyMoveCtor`, `OnlyCopyCtor`, `OnlyCopyCtorVisible`, and `ImplicitDeletedCopyCtor`.
- `CHECK-MESSAGES-CXX-14-17` and `CHECK-MESSAGES-CXX-20` distinguish standard-dependent behavior.

## Control Flow
The file constructs unique pointers from braced new-expressions involving types with constrained special member functions. The check must decide when rewriting to `make_unique<T>(...)` would require accessible copy/move operations or would be valid under newer aggregate rules.

## Dependencies
It includes `Inputs/smart-ptr/unique_ptr.h` and expects `<memory>` insertion. Language-standard macros select relevant test blocks.

## Integration Points
This integrates make-unique with access control, aggregate/list initialization semantics, special member function availability, and C++20 language-rule changes.

## Risks
Unsafe conversion can introduce compile errors by requiring inaccessible constructors. Standard-specific aggregate semantics make this area easy to regress when Clang AST behavior changes.

## Test/Build Signals
Both RUN lines must pass with their respective check suffixes. The expected warnings differ between C++14/17 and C++20-or-later.
