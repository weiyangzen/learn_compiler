# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/pointer-arithmetic-on-polymorphic-object-all.cpp

## Purpose
This test checks `bugprone-pointer-arithmetic-on-polymorphic-object` in its default, broader mode, where subclasses that inherit virtual functions are still diagnosed.

## Important APIs and Data Structures
The important data structures are `Base`, `Derived`, `FinalDerived`, `AbstractBase`, `AbstractInherited`, `AbstractOverride`, type aliases, pointer typedefs, and `TemplateHolder` using `std::map<Base *, T>`. The relevant operations are `+=`, `+`, post/pre increment and decrement, and subscript on polymorphic pointers.

## Control Flow
The test first diagnoses arithmetic on a `Base *` pointing at `Derived[]`, then covers same-type arrays, derived classes, final classes, abstract classes, function arguments, aliases, and a template map lookup. In default mode, `Derived *` and `AbstractOverride *` arithmetic still warn, while final classes and the template instantiation FIXME remain quiet.

## Dependencies
It depends on C++ class polymorphism detection, final-class detection, alias canonicalization, and the checker's default `IgnoreInheritedVirtualFunctions` behavior.

## Integration Points
It integrates the checker with C++ pointer expression matching, inheritance queries, type aliases, and a regression case where `this` is used as a map key rather than as pointer arithmetic.

## Risks
Risks include warning on final classes, missing alias-preserved polymorphic types, or suppressing inherited-virtual subclasses that this default-mode test intentionally diagnoses.

## Test/Build Signals
Signals are diagnostics on `Base`, `Derived`, `AbstractBase`, `AbstractInherited`, and `AbstractOverride` pointer arithmetic, and no diagnostics on `FinalDerived` or `_map[this]`.
