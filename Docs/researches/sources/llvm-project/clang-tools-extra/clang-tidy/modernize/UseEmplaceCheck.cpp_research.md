# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseEmplaceCheck.cpp

## Purpose
Implements `modernize-use-emplace`, replacing push-style insertion of temporaries with emplacement and removing unnecessary temporaries in existing emplace-like calls.

## Important APIs/Data Structures
Uses configurable string-list options for container names, smart pointers, tuple types, tuple factory functions, and emplace-like functions. Matchers bind push calls, emplace calls, temporary constructors, and `make_pair`/`make_tuple`.

## Control Flow
`registerMatchers` builds matchers for `push_back`, `push`, `push_front`, and emplace-like functions on configured containers. It excludes unsafe cases such as smart-pointer constructors, initializer lists, bit-fields, `new`, derived-to-base construction, private/protected constructors, and template instantiations. `check` chooses the matched call, optionally ignores implicit constructors, emits the appropriate diagnostic, rewrites the function name to emplace where needed, and removes the temporary construction or tuple factory wrapper.

## Dependencies
Depends on AST matchers and `../utils/OptionsUtils.h` for semicolon-separated option parsing.

## Integration Points
Registered as `modernize-use-emplace`. Options include `IgnoreImplicitConstructors`, `ContainersWithPushBack`, `ContainersWithPush`, `ContainersWithPushFront`, `SmartPointers`, `TupleTypes`, `TupleMakeFunctions`, and `EmplacyFunctions`.

## Risks
Emplacement can change overload resolution, exception/resource behavior, and access requirements. The matcher has many exclusions to avoid known semantic changes, but custom option lists can broaden risk.

## Test/Build Signals
Tests should cover all insertion methods, existing emplace calls, tuple factories, smart-pointer exclusions, initializer-list exclusions, bit-fields, `new`, private constructors, implicit constructor option, and custom option lists.
