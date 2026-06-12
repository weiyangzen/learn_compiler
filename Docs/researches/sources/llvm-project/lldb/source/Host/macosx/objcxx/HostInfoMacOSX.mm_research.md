# Research: sources/llvm-project/lldb/source/Host/macosx/objcxx/HostInfoMacOSX.mm

## Purpose
Implements macOS host information services: OS version/build, executable/support/plugin directories, host architecture support, Xcode/SDK/tool lookup, dyld shared-cache indexing, and bundle code-sign trust checks.

## Important APIs/Data Structures
- `HostInfoMacOSX` methods include `GetOSBuildString`, `GetOSVersion`, `GetMacCatalystVersion`, `GetProgramFileSpec`, support/header/plugin directory computation, architecture support, Xcode directory lookup, `GetSDKRoot`, `FindSDKTool`, shared-cache image lookup/indexing, and `IsBundleCodeSignTrusted`.
- `SharedCacheInfo` indexes shared-cache images by cache UUID, filename, and image UUID.
- `SharedCacheImageInfo`, `VirtualDataExtractor`, `DataBufferUnowned`, `XcodeSDK`, and cached `StringMap<ErrorOrPath>` are key structures.

## Control Flow
Version/build routines query plist/sysctl data and cache results. Directory routines derive paths from the LLDB shared library location, framework layout, command-line tools, or user home. SDK/tool lookup shells out to `xcrun`, trying `DEVELOPER_DIR`, the current shlib's Xcode, and default developer selection, then caches success or error. Shared-cache initialization dynamically probes dyld SPIs, optionally indexes the host shared cache through libdyld, falls back to dyld introspection or LLDB's mapped virtual memory, and builds filename/UUID maps after vectors are populated. Explicit shared-cache file indexing validates a supplied cache UUID/path before adding entries.

## Dependencies
Depends on CoreFoundation, Foundation, Security, dyld and dyld introspection SPIs, dispatch, sysctl, uuid, LLVM path/threading/RWMutex utilities, LLDB FileSystem/Host/Timer/DataExtractor/VirtualDataExtractor, and Xcode SDK support types.

## Integration Points
Feeds LLDB platform defaults, SDK selection, tool discovery, plugin lookup, debug-info lookup in dyld shared caches, and trust decisions for bundles.

## Risks
Many paths are cached permanently, including errors, so transient Xcode or filesystem issues can persist for process lifetime. Shared-cache code uses private/dynamically resolved SPIs and mapped unowned memory, making OS-version and lifetime assumptions critical. Shelling out to `xcrun` has timeout and environment sensitivity.

## Test/Build Signals
Tests should cover framework and non-framework directory layouts, `DEVELOPER_DIR` handling, SDK fallback names, `FindSDKTool`, shared-cache lookup by filename/UUID, explicit cache indexing, and trusted/untrusted bundle checks. Build signals include availability-guarded compilation across macOS SDK versions.
