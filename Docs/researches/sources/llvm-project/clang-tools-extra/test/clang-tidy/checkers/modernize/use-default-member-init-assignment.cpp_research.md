# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-default-member-init-assignment.cpp

## Purpose
This file tests `modernize-use-default-member-init` with `UseAssignment: true`. It verifies that constructor member initializers are moved to default member initializers using assignment syntax rather than brace syntax.

## Important APIs/Data Structures
The fixtures cover character, integer, floating, complex, bool, pointer, enum, string, and array members. It includes negative template cases and PR63285 array initialization cases with empty and explicit brace lists.

## Control Flow
The checker runs with assignment-style DMI enabled. Positive constructors have member initializers removed and member declarations rewritten to forms like `int j = 1;`, `bool b = false;`, and `double m_array[3] = {1.0, 2.0, 3.0};`.

## Dependencies
The file is self-contained and uses language built-ins such as `_Complex`. It depends on the checker option parser and C++ member initializer semantics.

## Integration Points
It integrates constructor initializer removal, member declaration rewriting, literal normalization, null pointer handling, enum value handling, array default member initializers, and assignment-style formatting.

## Risks
Assignment-style initialization can change behavior for narrowing or initializer-list-sensitive types if applied too broadly. Arrays and complex scalar spellings are especially fragile because the member declaration syntax differs from ordinary scalar members.

## Test/Build Signals
The `RUN` line configures `modernize-use-default-member-init.UseAssignment: true`. Passing requires warnings on eligible members and fixes that use `=` default member initializers.
