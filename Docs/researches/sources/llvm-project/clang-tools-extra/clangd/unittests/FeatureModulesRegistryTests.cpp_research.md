# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/FeatureModulesRegistryTests.cpp

## Purpose
This file verifies clangd's feature-module registry mechanism. It registers a dummy module in the unittest binary, confirms registry enumeration contains that module, constructs a `FeatureModuleSet` from the registry, and checks the module can contribute a tweak.

## Important APIs/Data Structures
- `FeatureModule`: base class implemented by local `Dummy`.
- `FeatureModuleRegistry::Add<Dummy>`: static registration object adding `dummy` to the registry.
- `FeatureModuleRegistry::entries()`: enumerates available module entries.
- `FeatureModuleSet::fromRegistry()`: instantiates registered modules.
- `Tweak`: base class implemented by `DummyTweak`, with `id()`, `prepare()`, `apply()`, `title()`, and `kind()`.
- Local stream operators for registry entries, iterator ranges, and tweaks: improve assertion diagnostics.

## Control Flow
Static initialization registers `Dummy` with name `dummy` and a description. The `DummyModule` test expects exactly one registry entry with that name, builds a module set, verifies it contains one module, asks the module to contribute tweaks, and expects a single tweak with id `DummyTweak`.

## Dependencies
The test includes `FeatureModule.h`, `refactor/Tweak.h`, `support/Logger.h`, and GTest/GMock. It extends LLVM `raw_ostream` printing for test diagnostics. The comment notes that, for this unittest executable, the file assumes all linked feature modules are registered only here.

## Integration Points
The registry pattern is how clangd tools opt into feature modules at link time. This test protects static-registration and tweak-contribution plumbing used by clangd executables that build module sets from registered entries.

## Risks
The test assumes no other feature modules are linked into the unittest executable; linking additional modules would change `entries()` and fail exact `ElementsAre`. Static initialization order and duplicate module names are implicit risks in registry-based designs. `DummyTweak::apply()` intentionally returns an error because only contribution and identity are under test.

## Test/Build Signals
The `FeatureModulesRegistryTest.DummyModule` test confirms registry enumeration, module instantiation, and tweak collection. Failures usually indicate link registration changes or a broken `FeatureModuleSet::fromRegistry()` path.
