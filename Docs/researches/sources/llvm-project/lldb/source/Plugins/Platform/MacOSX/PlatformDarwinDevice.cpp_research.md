# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformDarwinDevice.cpp

## Purpose
This file implements shared Darwin device support for platforms that use local DeviceSupport directories and local module caches to resolve modules from connected Apple devices.

## Important APIs/data structures
Important APIs include `GetContainedFilesIntoVectorOfFileSpecsCallback`, `AddSharedCacheDirectory`, `UpdateSDKDirectoryInfosIfNeeded`, `GetSDKDirectoryForCurrentOSVersion`, `GetSDKDirectoryForLatestOSVersion`, `GetDeviceSupportDirectory`, `GetDeviceSupportDirectoryForOSVersion`, `MakeCacheFolderForFile`, `BringInRemoteFile`, and `GetSharedModuleWithLocalCache`. `SDKDirectoryInfo` records a directory, build string, and OS version parsed from a DeviceSupport directory name.

## Control flow
`UpdateSDKDirectoryInfosIfNeeded` lazily populates SDK directory information from an explicit sysroot, Xcode DeviceSupport, the per-user Xcode cache, and `PLATFORM_SDK_DIRECTORY`. `AddSharedCacheDirectory` scans immediate children and arch subdirectories for `Symbols` directories. Current-OS selection prefers matching build strings, then exact version, major/minor version, and major-only version. If no current match is found, latest version is used. Module lookup first checks local shared cache, then DeviceSupport `Symbols`, then ordinary shared module lookup, then remote local-cache behavior. Remote cache behavior may use rsync, compare MD5 hashes, or fetch files via `GetFile`.

## Dependencies
The implementation depends on `PlatformDarwinDevice.h`, `Module`, `ModuleList`, `ModuleSpec`, `HostInfo`, `DynamicLoader`, `FileSpec`, file system utilities, logging, LLVM MD5 helpers, and environment access.

## Integration points
Subclasses provide `GetPlatformName` and `GetDeviceSupportDirectoryName`, which drive Xcode path construction. The module path integrates with `PlatformDarwin::GetModuleFromSharedCaches`, remote platform `CalculateMD5`, `GetFile`, local cache directories, rsync capability, and `ModuleList::GetSharedModule`.

## Risks
Directory matching is heuristic and relies on DeviceSupport naming conventions and `Symbols` subdirectories. Build-string filtering can exclude otherwise usable SDKs if build metadata differs. Remote cache freshness depends on MD5 availability; if remote MD5 fails, the code may transfer more conservatively. The environment variable `PLATFORM_SDK_DIRECTORY` is treated as one directory string.

## Test/build signals
Tests should create temporary DeviceSupport-like trees with version/build names and Symbols directories, then verify selection priority. Module resolution tests should cover shared cache hit, DeviceSupport hit, cache hit with matching MD5, cache replacement with differing MD5, rsync path, and missing cache path errors.
