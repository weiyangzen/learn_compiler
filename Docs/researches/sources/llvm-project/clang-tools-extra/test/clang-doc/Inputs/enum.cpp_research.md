# Research: sources/llvm-project/clang-tools-extra/test/clang-doc/Inputs/enum.cpp

## Purpose
Enum-rich clang-doc input fixture covering unscoped enums, scoped enums, fixed underlying types, anonymous enums, user-specified values, nested class enums, and namespaced enums.

## Important APIs/Data Structures
Defines `Color`, `Shapes`, `Size : uint8_t`, anonymous `long long` enum, `ColorUserSpecified`, `FilePermissions` nested enum, `Animals::AnimalType`, and `Vehicles::Car` with Doxygen comments.

## Control Flow
The clang-doc enum driver parses this file, extracts enum metadata and comments, and checks output across HTML, Markdown, mustache Markdown, and JSON.

## Dependencies
Standalone C++ fixture with local `typedef unsigned char uint8_t`; no external project headers are required.

## Integration Points
Consumed by `test/clang-doc/enum.cpp` via `%S/Inputs/enum.cpp`.

## Risks
Line-number and comment checks are sensitive to edits. Enumerator value spelling and anonymous enum handling are part of the expected output contract.

## Test/Build Signals
Pass signal is all enum-related FileCheck expectations matching generated docs.
