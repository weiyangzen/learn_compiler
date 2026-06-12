# Research: sources/llvm-project/clang-tools-extra/clang-tidy/altera/SingleWorkItemBarrierCheck.cpp

## Purpose
warns about barriers in kernels that appear to be single-work-item kernels or force NDRange execution.

## Important APIs/Data Structures
- `SingleWorkItemBarrierCheck::registerMatchers`
- `SingleWorkItemBarrierCheck::check`
- `SingleWorkItemBarrierCheck::storeOptions`

Diagnostics and rewrite messages:
- `kernel function %0 does not call 'get_global_id' or 'get_local_id'`
- `barrier call is in a single work-item and may error out`
- `kernel function %0 does not call an ID function and may be a viable`
- `barrier call will force NDRange execution; if single work-item`

Matched names and API spellings:
- `get_global_id`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"SingleWorkItemBarrierCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `get_global_id`.

## Integration Points
Compiled into the `altera` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `altera-single-work-item-barrier` should cover positive matches, negative matches, and diagnostic wording. Option tests should cover default and non-default configuration serialization.
