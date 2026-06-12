# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/pointer-arithmetic-on-polymorphic-object-decl-only.cpp

## Purpose
This companion test checks `bugprone-pointer-arithmetic-on-polymorphic-object` with `IgnoreInheritedVirtualFunctions: true`, narrowing diagnostics for classes that only inherit virtual behavior.

## Important APIs and Data Structures
The important data structures mirror the broad-mode test: `Base`, `Derived`, `FinalDerived`, `AbstractBase`, `AbstractInherited`, `AbstractOverride`, aliases, and pointer typedefs.

## Control Flow
The test still diagnoses arithmetic on base and abstract-base pointers, but suppresses `Derived *`, `AbstractOverride *`, and their aliases because they do not introduce unresolved dynamic-type risk under the configured rule. Final classes remain quiet.

## Dependencies
It depends on the checker option `IgnoreInheritedVirtualFunctions`, override/abstract-class analysis, final-class detection, and alias canonicalization.

## Integration Points
It integrates option-specific behavior with the same operator coverage as the broad-mode file.

## Risks
Risks include the option suppressing too much, such as abstract inherited bases, or too little, such as concrete classes that merely inherit a virtual destructor.

## Test/Build Signals
Signals are diagnostics for `Base *`, `AbstractBase *`, and `AbstractInherited *`, with no diagnostics for `Derived *`, `AbstractOverride *`, and final-derived cases.
