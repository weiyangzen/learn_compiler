# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/DurationRewriter.h

## Purpose
declares shared Abseil duration/time scale helpers, rewrite helpers, and matcher factories used by duration and time checks.

## Important APIs/Data Structures
- `DurationScale`
- `AST_MATCHER_FUNCTION`
- `AST_MATCHER_FUNCTION_P`

Matched names and API spellings:
- `::absl::ToDoubleHours`
- `::absl::Nanoseconds`

## Control Flow
This file supplies declarations or helper functions consumed by the surrounding clang-tidy checks; callers use the declared APIs during matcher construction, scale lookup, source rewriting, or diagnostics.

## Dependencies
Direct includes: `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `<cstdint>`, `<optional>`. Matched API spellings include `::absl::ToDoubleHours`, `::absl::Nanoseconds`.

## Integration Points
Included by the paired implementation and the `abseil` module registration path; declarations define the class contract that check factories instantiate.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; header/implementation drift can break module registration or option serialization.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: paired implementation tests instantiate this declaration and keep module registration valid.
