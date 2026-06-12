# Research: sources/llvm-project/clang-tools-extra/clangd/FeatureModule.cpp

## Purpose
Implements basic feature-module lifecycle storage, module-set registration, duplicate detection, and registry loading.

## Important APIs and Data Structures
`FeatureModule::initialize()` stores `Facilities` once. `facilities()` asserts initialization happened. `FeatureModuleSet::add()` appends untyped modules. `addImpl()` registers typed modules in a map keyed by per-type static IDs. `fromRegistry()` instantiates all LLVM registry entries.

## Control Flow
Server setup calls `initialize()` for each module. Module-set construction either adds explicit modules or iterates `FeatureModuleRegistry::entries()`, logs each module, instantiates it, and appends it to the set.

## Dependencies
Uses `FeatureModule.h`, clangd logging, and LLVM registry instantiation macro.

## Integration Points
Supports clangd main/server setup and out-of-tree feature module registration through LLVM's registry mechanism.

## Risks
`initialize()` asserts on double initialization, so lifecycle misuse is a hard debug failure. Duplicate typed modules are logged and rejected, while untyped `add()` cannot be looked up by concrete type.

## Test and Build Signals
Tests should cover facility access before/after initialization, duplicate typed adds, registry-based construction, and iteration order preservation.
