# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/MacOSX-DYLD/DynamicLoaderMacOS.cpp

## Purpose
This file implements the modern `macos-dyld` plugin. It uses debugserver/dyld SPI to fetch loaded binary metadata, installs dyld notifier breakpoints, responds to add/remove/remove-all/dyld-moved events, detects execs, gates image loading on dyld lock state, and retrieves shared-cache metadata.

## Important APIs/data structures
`CreateInstance` accepts Apple user-process triples only when `DynamicLoaderDarwin::UseDYLDSPI` returns true. `DoInitialImageFetch` clears preloaded images, asks `Process::GetLoadedDynamicLibrariesInfos` for either address-only or full binary information, parses JSON into `ImageInfo`, and loads modules through base helpers.

`NotifyBreakpointHit` decodes dyld notifier arguments using the process ABI and Clang scratch types. It handles mode 0 add, mode 1 remove, mode 2 remove all, and mode 3 dyld moved. `AddBinaries` fetches detailed binary information in batches of at most 600 load addresses unless expedited data already covers the new images.

`SetNotificationBreakpoint` first searches dyld for `lldb_image_notifier` or `gdb_image_notifier`, then falls back to reading the notification function pointer from `dyld_all_image_infos`.

## Control flow
On attach/launch, the base calls this file's initial fetch and notification setup. During the initial fetch, older debugservers may return full image records, while newer ones may return only load addresses; the plugin branches accordingly. On breakpoint hits, the plugin reads notifier arguments, obtains image load addresses from the stop packet or process memory, then delegates to add/unload helpers.

`ProcessDidExec` detects exec by changed image-info address or stopping at `_dyld_start` and clears pthread/TLS and libsystem initialization caches.

## Dependencies
The implementation uses LLDB breakpoint, debugger, module, plugin, section, symbol vendor, ABI, section-load list, stack frame, target, thread, logging, state, and Clang type-system APIs, plus local Darwin dynamic-loader headers.

## Integration points
It integrates with process dynamic-loader SPI methods (`GetLoadedDynamicLibrariesInfos`, `GetDynamicLoaderProcessState`, `GetSharedCacheInfo`), target breakpoint APIs, base class module loading, thread stop-packet binary info, and shared-cache consumers.

## Risks
The notifier argument path depends on a working ABI plugin; without one, shared libraries are not registered. The fallback image-info notification pointer uses hardcoded offsets into dyld structures. Batching avoids oversized packets but can still fail if debugserver returns incomplete data. The dyld handover path clears images and section load lists, so missed reinitialization would leave the target without modules.

## Test/build signals
Signals include initial image load count logs, notifier breakpoints resolving, dyld modes producing expected module events, successful dyld handover re-fetch, `IsFullyInitialized` tracking dyld process state, shared-cache JSON parsing with UUID/base/path/size, and safe/unsafe `CanLoadImage` results based on `_dyld_global_lock_held`.
