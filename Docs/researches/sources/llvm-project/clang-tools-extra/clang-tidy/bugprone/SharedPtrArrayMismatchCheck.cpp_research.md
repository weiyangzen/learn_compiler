# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SharedPtrArrayMismatchCheck.cpp

## Purpose
Specializes the smart-pointer array mismatch logic for `std::shared_ptr`, detecting construction of scalar shared pointers from `new[]` allocations.

## Important APIs/Data Structures
`SharedPtrArrayMismatchCheck` derives from `SmartPtrArrayMismatchCheck` and overrides the smart-pointer class matcher to name `::std::shared_ptr`. Includes visible here: `SharedPtrArrayMismatchCheck.h`. Defined functions/methods include `SharedPtrArrayMismatchCheck::SharedPtrArrayMismatchCheck`, `SharedPtrArrayMismatchCheck::getSmartPointerClassMatcher`.

## Control Flow
Construction passes the human-readable smart pointer name `shared` to the base check; matcher details and diagnostics are inherited from `SmartPtrArrayMismatchCheck`.

## Dependencies
Depends directly on `SmartPtrArrayMismatchCheck.h` and the AST matcher types used by the base class. Includes visible here: `SharedPtrArrayMismatchCheck.h`. Defined functions/methods include `SharedPtrArrayMismatchCheck::SharedPtrArrayMismatchCheck`, `SharedPtrArrayMismatchCheck::getSmartPointerClassMatcher`.

## Integration Points
Registers as a concrete bugprone check while sharing all matching/fix-it logic with the generic smart-pointer mismatch base.

## Risks
Correctness depends on the base matcher and on recognizing standard `shared_ptr` specializations; aliases or non-standard compatible classes are outside this specialization.

## Test/Build Signals
Build signal is successful override of the base matcher and constructor wiring; behavior tests should exercise shared pointer scalar-vs-array template arguments.
