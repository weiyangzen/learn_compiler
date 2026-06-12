# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteDarwinDevice.cpp

## Purpose
Implements shared behavior for remote Darwin device platforms, especially local SDK/device-support symbol lookup for remote Apple OS targets.

## Important APIs/data structures
Defines `SDKDirectoryInfo`, `GetStatus`, `GetFileInSDK`, `GetSymbolFile`, `GetSharedModule`, `GetConnectedSDKIndex`, and `GetSDKIndexBySDKDirectoryInfo`. Key fields are `m_sdk_directory_infos`, `m_last_module_sdk_idx`, and `m_connected_module_sdk_idx` inherited or declared in the class.

## Control flow
Status printing reports the selected SDK path and all SDK roots. Symbol lookup first searches the current OS device-support directory, then `Symbols.Internal`, then `Symbols`, then the platform path itself. Shared-module lookup updates SDK directory info, prefers the connected device build, reuses the last successful SDK index, tries the current OS-version SDK, then scans all SDKs before falling back to local cache, bundle search paths, and `ModuleList::GetSharedModule`.

## Dependencies
Depends on `PlatformDarwinDevice`, `FileSystem`, `HostInfo`, `ModuleList`, `Process`, `Target`, logging, and optional remote OS build information.

## Integration points
Inherited by remote iOS, macOS, tvOS, watchOS, bridgeOS, and XROS plugins. Uses each subclass's device-support and platform directory naming overrides.

## Risks
SDK matching is heuristic and path-order-dependent. Cached SDK indices can go stale across connections or OS-build changes. Missing local DeviceSupport content leads to slower fallback or unresolved modules.

## Test/build signals
Validate lookup order with synthetic DeviceSupport directories, connected-build selection, last-SDK reuse, local-cache fallback, and platform-file-spec preservation on loaded modules.
