# Research: sources/llvm-project/clang-tools-extra/clang-tidy/concurrency/ThreadCanceltypeAsynchronousCheck.h

## Purpose
Declares the pthread asynchronous cancellation-type check.

## Important APIs/data structures
The stateless class overrides matcher registration and diagnostics.

## Control flow
All behavior is implemented in the `.cpp`; the header supplies the clang-tidy callback interface.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration points
Included by both the concurrency and CERT module registration sources.

## Risks
No options are exposed to recognize project-specific cancellation wrappers.

## Test/build signals
Build coverage comes from implementation and module includes; tests should load both check aliases.

## Additional scope note
The header intentionally has no options: the policy is a single prohibited pthread cancellation mode, with all matching specificity handled in the implementation. The lack of a language gate also matters: pthread APIs can appear in C or C++ translation units, so the implementation relies on function and macro matching rather than C++-specific AST features.
