# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/make-shared.cpp

## Purpose
This is the main `modernize-make-shared` regression test. It verifies rewriting `std::shared_ptr<T>(new T(...))`, assignment, and reset patterns to `std::make_shared<T>(...)` where doing so is semantically safe.

## Important APIs/Data Structures
- RUN includes `%S/Inputs/smart-ptr` and starts from a local `shared_ptr.h` fixture.
- Fixture types include `Base`, `Derived`, `APair`, `DPair`, `Empty`, `Private`, and `Protected`.
- Test patterns include returns, local initialization, `auto`, `reset`, assignment, function arguments, placement new, inheritance, and constructor accessibility.
- `CHECK-FIXES` expects insertion of `<memory>`.

## Control Flow
The file starts with simple shared pointer construction and progressively tests more complex initialization forms, derived-to-base cases, placement new exclusions, private/protected constructor cases, and constructor argument preservation. The check rewrites only when the pointer type and allocated type can safely map to `make_shared`.

## Dependencies
It depends on `Inputs/smart-ptr/shared_ptr.h` to model smart pointer APIs without relying on the full standard library. The test uses clang-tidy fix validation.

## Integration Points
This integrates make-shared with AST matching of constructor calls, reset calls, assignments, new-expression initializers, access control, include insertion, and type equivalence.

## Risks
Unsafe rewrites can change access-control behavior, derived-to-base ownership semantics, placement new behavior, or default initialization. The test deliberately leaves some FIXME cases unconverted to avoid overreach.

## Test/Build Signals
The RUN line is `%check_clang_tidy %s modernize-make-shared %t -- -- -I %S/Inputs/smart-ptr`. Passing requires expected warnings/fixes and preservation of excluded cases.
