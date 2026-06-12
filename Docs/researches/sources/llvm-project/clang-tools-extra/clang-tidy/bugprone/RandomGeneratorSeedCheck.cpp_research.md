# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/RandomGeneratorSeedCheck.cpp

## Purpose
Implements detection of deterministic or weak seeding of C and C++ random generators, including default seed construction, constant seeds, and seeds sourced from disallowed types such as `time_t`.

## Important APIs/Data Structures
Defines `hasImplicitCtorInitField` for constructor initialization analysis. The class stores `RawDisallowedSeedTypes` and parsed `DisallowedSeedTypes`; match bindings include `ctor`, `field`, `seed`, and `srand`.

## Control Flow
The constructor parses the disallowed seed type list, `storeOptions` persists it, and `registerMatchers` finds standard random engine construction, `seed` member calls, implicit field initialization with default seeds, and `srand` calls. `check` dispatches between constructor, field, seed-call, and `srand` cases, with `checkSeed` warning on constants or disallowed seed source types.

## Dependencies
Depends on `ASTContext`, `ParentMapContext`, `ASTMatchFinder`, and `STLExtras`. It uses C++ standard random engine names, constructor expressions, fields, calls, parent maps, and type string comparison.

## Integration Points
Integrated as an AST check with the `DisallowedSeedTypes` option defaulting to `time_t,std::time_t`. It covers both C++ `<random>` engines and C `srand`.

## Risks
Type-name string matching for disallowed sources can be brittle across typedefs and qualification. The check intentionally warns on deterministic seeds, but deterministic tests or simulations may need suppression.

## Test/Build Signals
Tests should cover default construction, implicit field initialization, explicit constant seeds, variable seeds, `time_t`/`std::time_t`, configured disallowed types, `std::random_device`, `seed` calls, and `srand`. Build signals include matcher support for standard random engine names and parent-map access.
