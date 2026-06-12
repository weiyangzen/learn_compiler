# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidConstOrRefDataMembersCheck.h

## Purpose
Declares the C++ Core Guidelines check discouraging const or reference data members.

## Important APIs/data structures
The stateless class gates on C++ and overrides matcher registration and diagnostics.

## Control flow
The implementation supplies all field and record eligibility checks.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by implementation and the CppCoreGuidelines module registration.

## Risks
No options are available to suppress particular member categories.

## Test/build signals
Build coverage comes from module and implementation includes; behavior tests should use C++ mode.

## Additional scope note
The header is stateless, which means all copyability and movability reasoning is recomputed from AST declarations in the implementation rather than cached across matches. This makes build and test coverage especially dependent on the implementation file, where the check decides whether the containing record is copyable or movable enough for the guideline to apply.
