# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SharedPtrArrayMismatchCheck.h

## Purpose
Specializes the smart-pointer array mismatch logic for `std::shared_ptr`, detecting construction of scalar shared pointers from `new[]` allocations. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SharedPtrArrayMismatchCheck` derives from `SmartPtrArrayMismatchCheck` and overrides the smart-pointer class matcher to name `::std::shared_ptr`. Header-level state and overrides are the important API surface. Includes visible here: `SmartPtrArrayMismatchCheck.h`. Declared classes include `SharedPtrArrayMismatchCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `SmartPtrArrayMismatchCheck.h`. Declared classes include `SharedPtrArrayMismatchCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Correctness depends on the base matcher and on recognizing standard `shared_ptr` specializations; aliases or non-standard compatible classes are outside this specialization.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Build signal is successful override of the base matcher and constructor wiring; behavior tests should exercise shared pointer scalar-vs-array template arguments.
