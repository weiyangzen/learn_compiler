# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/MacOSX-DYLD/DynamicLoaderMacOS.h

## Purpose
This header declares the modern Darwin user-process dynamic-loader plugin, used on late-2016-and-newer Apple platforms where LLDB can query dyld SPI/debugserver for loaded binary information instead of directly parsing dyld internals.

## Important APIs/data structures
`DynamicLoaderMacOS` derives from `DynamicLoaderDarwin` and exposes plugin registration, `CreateInstance`, `ProcessDidExec`, `CanLoadImage`, `GetSharedCacheInformation`, and plugin naming.

It overrides `DoInitialImageFetch`, `NeedToDoInitialImageFetch`, notification breakpoint handling, `IsFullyInitialized`, and clearing. It adds modern-specific helpers for dyld handover breakpoints, binary addition from load addresses and structured data, notification address discovery from image infos, and dyld lock symbol lookup.

State includes `m_image_infos_stop_id`, notification breakpoint ID, dyld handover breakpoint ID, an optional image-info address used for exec detection, and `m_libsystem_fully_initalized`.

## Control flow
The plugin performs an initial image fetch through process-provided dynamic-library info, installs a breakpoint on dyld's notifier function or its function pointer, then reacts to notifier modes for add, remove, remove-all, and dyld-moved handover.

## Dependencies
The header depends on LLDB dynamic-loader/process/file/structured-data/UUID APIs and the local `DynamicLoaderDarwin` base. It also uses vectors and recursive mutexes.

## Integration points
This plugin integrates with debugserver/libdyld SPI for loaded binary information, shared cache information, dyld process state, notification callbacks, dyld handover from launch dyld to shared-cache dyld, and base-class module/section mapping.

## Risks
The plugin relies on process support for dynamic-loader SPI calls and structured JSON data. Notification setup may need fallback raw function-pointer breakpoints when dyld is not yet represented as a module. Exec detection uses heuristics when explicit process reasons are unavailable.

## Test/build signals
Runtime signals include plugin selection by `UseDYLDSPI`, successful initial image fetch, valid `lldb_image_notifier` or `gdb_image_notifier` breakpoint placement, correct handling of dyld notify modes, shared-cache UUID/base/path reporting, and `CanLoadImage` rejecting dlopen only when dyld lock/startup conditions are unsafe.
