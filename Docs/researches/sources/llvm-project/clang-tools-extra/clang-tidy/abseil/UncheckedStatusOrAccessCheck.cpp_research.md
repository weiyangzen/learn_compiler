# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/UncheckedStatusOrAccessCheck.cpp

## Purpose
uses flow-sensitive analysis to report unchecked access to `absl::StatusOr` values.

## Important APIs/Data Structures
- `UncheckedStatusOrAccessCheck::registerMatchers`
- `UncheckedStatusOrAccessCheck::check`
- `UncheckedStatusOrAccessCheck::isLanguageVersionSupported`

Diagnostics and rewrite messages:
- `unchecked access to 'absl::StatusOr' value`

## Control Flow
Matcher registration narrows analysis to functions or constructors that contain StatusOr-related calls. The callback skips uncompilable or templated code, runs the flow-sensitive model, and emits diagnostics at returned source locations.

## Dependencies
Direct includes: `"UncheckedStatusOrAccessCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Analysis/FlowSensitive/DataflowAnalysis.h"`, `"clang/Analysis/FlowSensitive/Models/UncheckedStatusOrAccessModel.h"`, `"clang/Basic/SourceLocation.h"`, `"llvm/ADT/SmallVector.h"`, `"llvm/Support/Error.h"`.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
template instantiations can duplicate diagnostics or hide dependent semantics; dataflow analysis may be conservative, expensive, or skipped after compile errors.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-unchecked-status-or-access` should cover positive matches, negative matches, and diagnostic wording.
