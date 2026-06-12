# Research: sources/llvm-project/clang-tools-extra/clang-tidy/boost/UseToStringCheck.cpp

## Purpose
replaces integer `boost::lexical_cast<std::string/wstring>` calls with `std::to_string/wstring`.

## Important APIs/Data Structures
- `AST_MATCHER`
- `UseToStringCheck::registerMatchers`
- `UseToStringCheck::check`

Diagnostics and rewrite messages:
- `use std::to_%0 instead of boost::lexical_cast<std::%0>`

Matched names and API spellings:
- `std::basic_string`
- `boost::lexical_cast`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"UseToStringCheck.h"`. Matched API spellings include `std::basic_string`, `boost::lexical_cast`.

## Integration Points
Compiled into the `boost` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; template instantiations can duplicate diagnostics or hide dependent semantics; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `boost-use-to-string` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`.
