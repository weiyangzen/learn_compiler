# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/MacOSX-DYLD/DynamicLoaderDarwin.cpp

## Purpose
This file implements the shared Darwin dynamic-loader behavior used by both modern dyld-SPI and legacy `dyld_all_image_infos` plugins. It handles module discovery from `ImageInfo`, shared-cache fallback, in-memory module loading, section load/unload mapping, JSON image parsing, special dyld/executable handling, trampoline stepping, equivalent symbols, Objective-C unwind policy, TLS lookup, and dyld-SPI eligibility.

## Important APIs/data structures
`FindTargetModuleForImageInfo` searches target images, creates modules from file paths/UUIDs, queries host shared-cache image data, or reads modules from process memory. `JSONImageInformationIntoImageInfo` translates debugserver structured data into `ImageInfo` and `Segment` records and computes slides.

`PreloadModulesFromImageInfos` optionally uses the debugger thread pool for parallel module loading. `AddModulesUsingPreloadedModules` appends image infos, maps sections, handles commpage objects, emits module-load notifications, and merges simulator/macCatalyst architecture metadata. `UnloadImages` and `UnloadAllImages` remove section mappings and target modules.

`GetThreadLocalData` reads Darwin TLS descriptors and resolves TLS via a thunk or `pthread_getspecific` call using `ThreadPlanCallFunction`.

## Control flow
Attach/launch flow calls `PrivateInitialize`, subclass `DoInitialImageFetch`, and subclass `SetNotificationBreakpoint`. Image add flow parses image metadata, preloads modules, updates dyld/executable special cases, maps sections, and notifies `ModulesDidLoad`. Image unload flow finds modules by header address, unloads sections, removes image-info entries, and removes modules from the target.

Stepping flow detects trampoline, reexport, resolver, and branch-island symbols and creates either run-to-address or single-instruction thread plans. Process-state flow retries initial fetch and notification setup when stopped and not yet fully installed.

## Dependencies
The implementation uses LLDB debugger, module, plugin, section, expression, file system, host info, object file, ABI, thread-plan, target, thread, data-buffer, logging, Objective-C runtime, and Clang type-system APIs. It uses LLVM's `ThreadPoolTaskGroup`.

## Integration points
This file is the main integration layer between dyld image metadata and LLDB's target image/section state. It also integrates with debugserver JSON protocols, host shared-cache lookup, target parallel module loading, Objective-C language runtime unwind policy, and process live-memory reads.

## Risks
Incorrect JSON shape or incomplete segment metadata prevents image loading. In-memory module fallback can be expensive and may lack debug symbols. Shared-cache lookup depends on UUID/path consistency and host compatibility. Section overlap handling is special-cased for `__LINKEDIT`. TLS function calls can fail if the process cannot run code or if pthread symbols are unavailable.

## Test/build signals
Signals include successful JSON parsing for images, correct executable/dyld detection, module load/unload notifications matching dyld events, section load addresses equal segment vmaddr plus slide, no duplicate load notifications for unchanged stop IDs, valid `_dyld_start` address lookup, and successful TLS resolution on modern and legacy Darwin TLS layouts.
