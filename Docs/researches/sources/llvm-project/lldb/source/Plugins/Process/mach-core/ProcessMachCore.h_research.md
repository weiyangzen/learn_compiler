# Research: sources/llvm-project/lldb/source/Plugins/Process/mach-core/ProcessMachCore.h

## Purpose
Declares the Mach-O core postmortem process plugin interface and its internal state for memory mapping and binary/dynamic-loader discovery.

## Important APIs/data structures
- `ProcessMachCore : PostMortemProcess` implements plugin creation, core loading, dynamic-loader selection, process queries, memory reads, thread-list updates, and memory-region queries.
- `VMRangeToFileOffset` maps virtual memory ranges to file offset ranges; `VMRangeToPermissions` maps virtual memory ranges to LLDB permission flags.
- State fields include `m_core_module_sp`, `m_dyld_addr`, `m_dyld_all_image_infos_addr`, `m_mach_kernel_addr`, and `m_dyld_plugin_name`.
- `CorefilePreference` chooses which interpretation wins if a dump contains both user dyld and kernel images.

## Control flow
The declared lifecycle starts with plugin creation and `DoLoadCore`, then populates memory regions, loads binaries, selects a dynamic loader, and lazily creates threads when LLDB updates the thread list. Memory-region and memory-read calls use the cached range maps.

## Dependencies
Depends on `PostMortemProcess`, LLDB `Status`, `ConstString`, `FileSpec`, module and memory-region concepts, plus `ThreadMachCore` as a friend.

## Integration points
The plugin integrates with LLDB's core-file loading pipeline as `mach-o-core`. Dynamic-loader plugins rely on `GetImageInfoAddress`, and `ThreadMachCore` relies on `GetCoreObjectFile` and process friendship for core thread context access.

## Risks
The header encodes several private invariants: memory ranges must be built before reads, dynamic-loader selection depends on address fields, and thread creation assumes `m_core_module_sp` has a valid object file. The fixed corefile preference may misclassify unusual dumps.

## Test/build signals
Header changes are validated by the Mach core plugin build. Runtime signals include successful core loading, image discovery, memory reads, thread enumeration, and dynamic-loader callbacks for user and kernel-style Mach-O core files.
