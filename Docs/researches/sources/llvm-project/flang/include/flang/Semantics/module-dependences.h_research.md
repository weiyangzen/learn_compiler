# Research: sources/llvm-project/flang/include/flang/Semantics/module-dependences.h

## Purpose
Defines a small container for recording module dependencies and their required checksum/hash values, separated by intrinsic versus non-intrinsic module status.

## Important APIs/Data Structures
- `ModuleCheckSumType = std::uint64_t`.
- `ModuleDependences` stores `intrinsicMap_` and `nonIntrinsicMap_`.
- `AddDependence(std::string &&name, bool intrinsic, ModuleCheckSumType hash)`.
- `GetRequiredHash(const std::string &name, bool intrinsic)` returns `std::optional<ModuleCheckSumType>`.

## Control Flow
Adding a dependency inserts or replaces the hash in the intrinsic or non-intrinsic map. Lookup checks the selected map and returns the hash if present or `std::nullopt` otherwise.

## Dependencies
Includes `<cinttypes>`, `<map>`, `<optional>`, and `<string>`.

## Integration Points
Used by semantic/module processing to track module file dependencies and validate required hashes independently for intrinsic and user modules with the same name.

## Risks
The class is case/string-key sensitive according to the provided module name. Intrinsic and non-intrinsic dependencies are intentionally separate; using the wrong boolean can miss or mismatch required hashes. Insert-or-assign means later dependencies overwrite earlier hashes.

## Test/Build Signals
Tests should cover adding and retrieving intrinsic and non-intrinsic modules, missing lookups, replacement behavior, and same-name modules in both maps. Build signal is straightforward header-only compilation.
