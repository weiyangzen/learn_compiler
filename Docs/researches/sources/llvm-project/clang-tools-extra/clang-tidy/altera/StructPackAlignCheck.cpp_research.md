# Research: sources/llvm-project/clang-tools-extra/clang-tidy/altera/StructPackAlignCheck.cpp

## Purpose
computes struct size, padding, and alignment to suggest Altera-friendly packing/alignment attributes.

## Important APIs/Data Structures
- `declarations`
- `as`
- `StructPackAlignCheck::registerMatchers`
- `StructPackAlignCheck::computeRecommendedAlignment`
- `StructPackAlignCheck::check`
- `StructPackAlignCheck::storeOptions`

Diagnostics and rewrite messages:
- `accessing fields in struct %0 is inefficient due to padding; only`
- `use \`
- `accessing fields in struct %0 is inefficient due to poor alignment;`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"StructPackAlignCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/AST/RecordLayout.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `<cmath>`.

## Integration Points
Compiled into the `altera` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
template instantiations can duplicate diagnostics or hide dependent semantics; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `altera-struct-pack-align` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`. Option tests should cover default and non-default configuration serialization.
