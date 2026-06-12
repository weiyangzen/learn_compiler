# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/MacOSX-DYLD/DynamicLoaderMacOSXDYLD.h

## Purpose
This header declares the legacy Darwin user-process dynamic-loader plugin. It is used for older Apple platforms or non-live sessions where LLDB reads dyld's `dyld_all_image_infos` data structure directly instead of using newer dyld SPI.

## Important APIs/data structures
`DynamicLoaderMacOSXDYLD` derives from `DynamicLoaderDarwin` and exposes plugin registration, creation, exec detection, `CanLoadImage`, shared-cache information, and full-initialization checks.

`DYLDAllImageInfos` stores version, dylib info count/address, notification address, shared-region/process flags, libSystem initialization, and dyld image load address. It validates versions 1 through 6 in its local helper.

Protected helpers read dyld memory, parse Mach-O headers/load commands, initialize from all-image-infos, add/remove modules from dyld image-info arrays, update image headers/load commands, and set notification breakpoints.

## Control flow
The plugin's initial fetch tries `Process::GetImageInfoAddress`, determines whether it points at dyld's Mach-O header or all-image-infos, reads dyld metadata, initializes the module list, and installs a notification breakpoint at dyld's notification function. Breakpoint hits decode dyld notifier arguments and add or remove modules by reading arrays of image info tuples.

## Dependencies
The header depends on Mach-O, LLDB dynamic-loader/process/file/structured-data/UUID APIs, and the common `DynamicLoaderDarwin` base.

## Integration points
It integrates with process image-info addresses, dyld's in-memory structures, target module/section state through the base class, ABI argument decoding, and shared-cache metadata embedded in newer `dyld_all_image_infos` layouts.

## Risks
The plugin relies on dyld private structure layout and hardcoded fallback addresses for dyld on different architectures. It must handle cases where dyld is actively updating image infos and the list address is temporarily zero. Version validation in the struct is narrow, while implementation code also reads newer shared-cache fields by version.

## Test/build signals
Runtime signals include correct selection when `UseDYLDSPI` is false, successful dyld Mach-O header read, non-invalid all-image-infos address, notification breakpoint creation, module additions/removals from dyld image arrays, and `IsFullyInitialized` matching `libSystemInitialized`.
