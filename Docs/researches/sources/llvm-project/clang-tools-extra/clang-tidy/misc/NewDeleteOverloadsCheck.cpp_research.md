# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/NewDeleteOverloadsCheck.cpp

## Purpose
Implements a C++ check that verifies overloaded `operator new`/`delete` and array forms are declared in corresponding pairs at the same scope or inherited from accessible base classes.

## Important APIs/Data Structures
The custom matcher `isPlacementOverload` excludes placement allocation/deallocation operators, including variadic placement forms and sized deallocation. Helper functions map new/delete operators to their corresponding counterpart, format operator names, compare overload kinds, and search base classes. The implementation stores matched overloads in `Overloads` by enclosing `CXXRecordDecl *` or null for non-members.

## Control Flow
`registerMatchers` matches non-implicit, non-placement, non-deleted, non-private allocation operators. `check` records each match in the overload map. `onEndOfTranslationUnit` scans overloads per declaration context, searches for a corresponding counterpart in the same context or an accessible base, and diagnoses declarations without a match.

## Dependencies
Uses clang AST matchers, overloaded operator metadata, C++ method/base APIs, AST context size type, and LLVM algorithms.

## Integration Points
Registered as `misc-new-delete-overloads`; defers diagnostics until end of translation unit.

## Risks
Dependent bases are assumed to have matching overloads to avoid false positives. Placement and sized deallocation classification is nuanced and tied to language options.

## Test/Build Signals
Tests should cover global and member operators, array forms, private/deleted operators, placement forms, sized deallocation, base-class matches, and dependent bases.
