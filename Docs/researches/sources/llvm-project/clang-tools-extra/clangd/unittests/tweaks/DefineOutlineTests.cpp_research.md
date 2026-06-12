# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/DefineOutlineTests.cpp

## Purpose
This file tests the `DefineOutline` tweak, which moves inline function bodies out of declarations into a suitable implementation location or creates an out-of-line definition from a declaration.

## Important APIs/data structures
It uses `TWEAK_TEST(DefineOutline)`, `TWEAK_WORKSPACE_TEST(DefineOutline)`, `TweakTesting`, `TestFS`, `Workspace`, edited-file matchers, and gMock. Important tested entities include methods, constructors, destructors, function templates, class templates, default arguments, virtual/static/explicit specifiers, macros, namespaces, and corresponding source/header resolution.

## Control flow
Availability tests distinguish source vs header files, free functions vs methods, out-of-line definitions, deleted members, unnamed or templated contexts, and anonymous namespaces. Apply tests compare exact header and source edits for moving or creating definitions. Workspace tests verify corresponding source discovery and insertion near neighboring definitions.

## Dependencies
It depends on clangd tweak testing, mock filesystem/workspace support, and gtest/gmock.

## Integration points
The tweak integrates selection analysis, AST declaration rewriting, header/source matching via `getCorrespondingHeaderOrSource`, source insertion heuristics, namespace qualification, and macro spelling handling.

## Risks
Outlining is sensitive to C++ spelling details: default arguments must stay only on declarations, return and function names must be qualified correctly, specifiers may need removal from the out-of-line definition, macro specifiers may be unremovable, and insertion location should preserve nearby definition order.

## Test/build signals
Passing indicates `DefineOutline` produces correct declaration/body splits, edits the expected files, rejects unsafe selections, and finds sensible implementation insertion points.
