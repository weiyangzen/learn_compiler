# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/MacOSX-DYLD/DynamicLoaderMacOSXDYLD.cpp

## Purpose
This file implements the legacy `macosx-dyld` plugin. It locates dyld, reads `dyld_all_image_infos`, parses Mach-O headers and load commands from process memory, tracks initial and incremental image lists, installs dyld notification breakpoints, detects execs, and extracts shared-cache information from dyld metadata.

## Important APIs/data structures
`CreateInstance` selects Apple user-process targets only when `UseDYLDSPI` is false. `DoInitialImageFetch` uses `Process::GetImageInfoAddress`, Mach-O magic checks, all-image-infos probing, and architecture-specific fallback dyld addresses.

`ReadDYLDInfoFromMemoryAndSetNotificationCallback` parses dyld's Mach-O, discovers `dyld_all_image_infos` via symbols or `__all_image_info`, initializes current images, and registers dyld as loaded. `ReadAllImageInfosStructure` reads different dyld structure sizes by version, corrects slid dyld addresses, and caches by stop ID.

`ReadImageInfos` decodes arrays of dyld image tuples: mach header address, path pointer, and mod date. `ParseLoadCommands` extracts segments, UUID, and `LC_ID_DYLINKER`; `UpdateImageInfosHeaderAndLoadCommands` fills missing Mach-O details and updates the executable module.

## Control flow
Initial flow discovers dyld/all-image-infos, initializes from the current dyld list, removes pre-run modules that never loaded, appends dyld, and sets the notification breakpoint. On notification breakpoint hits, it first attempts one-time initialization from all-image-infos, then uses ABI-decoded arguments to add or remove modules from an image-info array.

Add flow prefers process-provided structured image info, falls back to raw dyld tuple reads plus Mach-O parsing, then delegates module mapping to the base. Remove flow reads removed tuples, matches existing image infos by address, unloads sections with the old segment metadata, removes target modules, and updates stop ID.

## Dependencies
The file uses LLDB breakpoint, debugger, module, module spec, plugin, section, function/object file, ABI, register/thread/stack-frame, thread-plan, data-buffer, logging, state, Objective-C runtime, and Clang type-system APIs. It includes Apple UUID compatibility on non-Apple hosts.

## Integration points
It integrates with dyld private memory layouts, target executable replacement, base Darwin section/module mapping, process image-info address APIs, target breakpoints, debugserver structured image-info fallback, and shared-cache consumers.

## Risks
Hardcoded dyld fallback addresses and raw structure offsets are brittle across dyld revisions. The all-image-infos version handling reads newer fields for shared cache but the struct helper validates only up to version 6. If `dylib_info_addr` is zero while dyld is mutating the list, initialization defers and relies on a later breakpoint. Notification setup depends on resolving the notification load address after dyld sections are mapped.

## Test/build signals
Signals include dyld header parsing success for 32-bit and 64-bit Mach-O, correct byte-order detection, all-image-infos version/count/address logging, initial image list population, notification breakpoint hits for add/remove, shared-cache UUID/base extraction from versions 13 and 15+, and `CanLoadImage` returning success only when `dylib_info_addr` is nonzero.
