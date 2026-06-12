# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/StdAllocatorConstCheck.cpp

## Purpose
This implementation detects std::allocator<const T>, which is non-portable and problematic for standard containers. It belongs to the `portability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 64 lines long in this checkout.

## Important APIs/data structures
- includes `"StdAllocatorConstCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`
- defines methods: `StdAllocatorConstCheck::registerMatchers`, `StdAllocatorConstCheck::check`
- diagnostic: "container using std::allocator<const T> is a deprecated libc++ "

## Control flow
- registers matcher: typeLoc( anyOf(templateSpecializationTypeLoc(), qualifiedTypeLoc( hasUnqualifiedLoc(templateSpecializationTypeLoc()))), loc(qualType(anyOf( recordType(hasDeclaration(classTemplateSpecializationDecl( HasContainerName, anyOf( hasTemplateArgument(1, refersToType(...
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"StdAllocatorConstCheck.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired header declares `StdAllocatorConstCheck` for module registration and external construction by clang-tidy factories.

## Risks
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/StdAllocatorConstCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
