# Research: sources/llvm-project/flang/include/flang/Common/template.h

## Purpose
This file collects template metaprogramming utilities for searching, mapping, combining, and visiting tuple/variant type lists.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type PREDICATE`
- `type SearchTypeListHelper`
- `type MatchType`
- `type Match`
- `type OverMembersHelper`
- `type T`
- `type SearchMembersHelper`
- `type Scanner`
- `function value`
- `function constexpr`
- `function JoinOptional`
- `function move`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `"idioms.h"`
- `"variant.h"`
- `<functional>`
- `<optional>`
- `<tuple>`
- `<type_traits>`
- `<vector>`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
