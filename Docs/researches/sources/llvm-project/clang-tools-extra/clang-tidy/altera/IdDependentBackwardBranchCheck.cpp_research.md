# Research: sources/llvm-project/clang-tools-extra/clang-tidy/altera/IdDependentBackwardBranchCheck.cpp

## Purpose
tracks OpenCL work-item ID dependent values and warns on ID-dependent loop back edges.

## Important APIs/Data Structures
- `IdDependentBackwardBranchCheck::registerMatchers`
- `IdDependentBackwardBranchCheck::hasIdDepVar`
- `IdDependentBackwardBranchCheck::hasIdDepField`
- `IdDependentBackwardBranchCheck::saveIdDepVar`
- `IdDependentBackwardBranchCheck::saveIdDepField`
- `IdDependentBackwardBranchCheck::saveIdDepVarFromReference`
- `IdDependentBackwardBranchCheck::saveIdDepFieldFromReference`
- `IdDependentBackwardBranchCheck::getLoopType`
- `IdDependentBackwardBranchCheck::check`

Diagnostics and rewrite messages:
- `backward branch (%select{do|while|for}0 loop) is ID-dependent due`

Matched names and API spellings:
- `get_global_id`
- `get_local_id`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"IdDependentBackwardBranchCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `get_global_id`, `get_local_id`.

## Integration Points
Compiled into the `altera` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `altera-id-dependent-backward-branch` should cover positive matches, negative matches, and diagnostic wording.
