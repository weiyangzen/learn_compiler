# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/return-const-ref-from-parameter.cpp

## Purpose
This C++ test validates `bugprone-return-const-ref-from-parameter`, which warns when a function returns a const reference parameter and may therefore return a dangling reference from temporaries.

## Important APIs and Data Structures
Important data structures include aliases `T`, `TConst`, `TConstRef`, templates `Wrapper`, `Identity`, and `ConstRef`, namespaces for invalid, valid, overload, attribute, and lambda cases.

## Control Flow
The invalid section returns const-reference parameters from ordinary functions, templates, member functions, lambdas, and conditional expressions. The valid section covers mutable references, rvalue references, value returns, wrapper construction, non-instantiated dependent functions, and `[[clang::lifetimebound]]`. Overload tests verify that an rvalue overload can suppress the warning only when signatures truly match.

## Dependencies
It depends on C++ template instantiation and `-fno-delayed-template-parsing` in the RUN line.

## Integration Points
It integrates lifetime-risk detection with templates, aliases, overload sets, lambdas, and attributes.

## Risks
Risks include false positives for overloads that safely handle temporaries and false negatives in instantiated dependent return types.

## Test/Build Signals
Signals are expected warnings on returned const-reference parameters and silence in valid or lifetimebound cases.
