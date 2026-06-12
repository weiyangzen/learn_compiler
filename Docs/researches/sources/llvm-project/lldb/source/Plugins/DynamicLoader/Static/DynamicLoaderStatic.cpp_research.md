# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Static/DynamicLoaderStatic.cpp

## Purpose
`DynamicLoaderStatic.cpp` implements LLDB's minimal static-image dynamic loader. It is selected for forced use, unknown OS targets excluding WASM/Hexagon, or raw-image object files, and maps modules at their file addresses when no load addresses are already known.

## Important APIs and Data Structures
Important functions are `CreateInstance()`, `DidAttach()`, `DidLaunch()`, `LoadAllImagesAtFileAddresses()`, `GetStepThroughTrampolinePlan()`, `CanLoadImage()`, and plugin registration routines. It uses `ModuleList`, `ObjectFile`, `SectionList`, `Target::GetSectionLoadAddress()`, and `Module::SetLoadAddress()`.

## Control flow
Creation first checks forced mode, then unknown OS with architecture exclusions, then raw-image strata. Attach and launch both call `LoadAllImagesAtFileAddresses()`. That routine disables JIT, scans all target modules, detects whether any section already has a load address, and for modules with none sets load addresses with slide zero. Changed modules are batched into `ModulesDidLoad()`.

## Dependencies
The file depends on LLDB core modules, plugin manager, section/object-file APIs, section load lists, target state, and `DynamicLoader` common behavior.

## Integration points
This plugin is a fallback for static or raw debugging sessions. It updates the target's section load list and module-load notifications but does not monitor runtime library changes.

## Risks
The plugin intentionally avoids mutating modules that already have any load address; partial address state may therefore remain partial. It disables JIT for static sessions, which is correct for the plugin's target model but visible to expression execution. `CanLoadImage()` returns an error for dynamic loading.

## Test/build signals
Signals include successful static plugin registration, correct selection for raw images, section load addresses equal to file addresses, no trampoline plans, and expected image-load rejection messages.
