# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/FreeBSD-Kernel/DynamicLoaderFreeBSDKernel.cpp

## Purpose
This file implements LLDB's `freebsd-kernel` dynamic-loader plugin. It detects a FreeBSD kernel ELF image, loads the kernel and kmods into the target, maps their sections to live addresses, and enumerates kernel modules through the kernel `linker_files` list.

## Important APIs/data structures
The plugin registers with `LLDB_PLUGIN_DEFINE`, `PluginManager::RegisterPlugin`, and `PluginManager::UnregisterPlugin`. Static helpers classify modules as kernel, kmod, and relocatable object files using `ObjectFile` type/strata.

`KModImageInfo::ReadMemoryModule` reads ELF headers and a bounded program-header-sized memory module from the process. `LoadImageUsingMemoryModule` finds or creates the on-disk/module-cache `ModuleSP`, downloads kernel symbols when possible, reads memory modules, computes fixed slides when memory ELF load addresses disagree with the reported kld load address, and maps sections in the target. Relocatable kmods are handled specially by setting a single module load address.

## Control flow
`CreateInstance` rejects non-FreeBSD or non-kernel executable contexts unless forced, finds a candidate kernel address from `Process::GetImageInfoAddress` or the executable load address, verifies it as an ELF executable, and constructs the plugin.

`DidAttach` and `DidLaunch` reinitialize state and call `Update`. `Update` loads kernel modules and calls the placeholder notification breakpoint function. `LoadKernelModules` seeds `m_kernel_image_info`, loads the kernel module, invokes the operating-system plugin, locates the `linker_files` symbol, and triggers `ReadAllKmods`.

`ReadAllKmods` reads the list head, then `ParseKmods` builds a fresh kmod list. It unloads currently registered kmods, loads the discovered ones, preserves known UUIDs by kld name, and sends module load/unload notifications.

## Dependencies
The implementation uses LLDB breakpoint, debugger, module, section, symbol, process, target, operating-system plugin, register/thread, logging, and data-buffer APIs. It depends on `Plugins/ObjectFile/ELF/ObjectFileELF.h` and LLVM ELF headers for ELF parsing and fixed-slide handling.

## Integration points
The plugin integrates with target image lists, `ReadModuleFromMemory`, `DownloadObjectAndSymbolFile`, section load address mapping, `ModulesDidLoad`, `ModulesDidUnload`, and FreeBSD kernel linker metadata symbols. `CanLoadImage` explicitly denies user-driven shared-object loading into kernel sessions.

## Risks
`CheckForKernelImageAtAddress` writes through `read_error` even in paths where callers may pass null in the implementation, which is a defensive-code concern. Kmod list parsing depends on kernel-provided offset symbols and fixed-size 255-byte path/name buffers. Relocatable object handling is simplified and may not map all sections precisely. `SetNotificationBreakPoint` is empty, so live updates are not wired in this file.

## Test/build signals
Useful build signals are successful linkage against ELF and target libraries. Runtime signals include kernel UUID output, architecture adjustment from ELF machine type, kernel slide reporting, `linker_files` discovery, correct filtering of the `kernel` pseudo-entry, section load addresses set for kmods, and `CanLoadImage` returning an error in kernel mode.
