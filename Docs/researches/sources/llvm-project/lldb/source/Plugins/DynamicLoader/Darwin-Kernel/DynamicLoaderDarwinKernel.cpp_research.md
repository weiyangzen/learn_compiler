# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Darwin-Kernel/DynamicLoaderDarwinKernel.cpp

## Purpose
Implements LLDB's dynamic-loader plugin for Darwin kernels. It locates a kernel image in target memory, loads the kernel module, tracks kernel extensions through the in-kernel summary list, reacts to kext-change notifications, and exposes plugin settings controlling kext loading and KASLR scan aggressiveness.

## Important APIs and Data Structures
Key types are `DynamicLoaderDarwinKernel`, nested `KextImageInfo`, `KextImageInfo::collection`, `KASLRScanType`, and `DynamicLoaderDarwinKernelProperties`. Important methods include `CreateInstance`, kernel search helpers, `ReadMachHeader`, `CheckForKernelImageAtAddress`, `LoadKernelModuleIfNeeded`, `ReadKextSummaryHeader`, `ReadKextSummaries`, `ParseKextSummaries`, `ReadAllKextSummaries`, `SetNotificationBreakpointIfNeeded`, `PrivateProcessStateChanged`, `CanLoadImage`, and plugin registration/debugger-settings functions.

## Control flow
Factory creation rejects non-kernel executables and non-Apple triples unless forced or unknown. Kernel search proceeds through process-provided image info, same-file-load address, lowglo debug hints, near-PC scanning, and optional exhaustive scanning. Once constructed, attach/launch initialization loads the kernel, sets a notification breakpoint on `OSKextLoadedKextSummariesUpdated`, reads kext summary headers, diffs current summaries against `m_known_kexts`, loads/unloads modules, and notifies the target of module changes.

## Dependencies
Depends on Mach-O object-file support, Darwin kernel platform support, LLDB breakpoint, debugger, module, progress, property, object-file, operating-system, register, stack-frame, target, thread-plan, address-mask, data-buffer, logging, and state APIs. Generated property includes come from the Darwin-Kernel CMake tablegen rules.

## Integration points
Registered as a dynamic-loader plugin and initialized with debugger settings under `darwin-kernel`. It integrates with target platform selection, process code/data address masks, target module load/unload notifications, breakpoint callbacks, live memory reads, and `ObjectFileMachO`.

## Risks
Memory scanning can be unsafe on early or fragile targets, so scan type settings are critical. Kernel/kext detection depends on Mach-O headers, UUIDs, and architecture compatibility. Kext summary parsing validates improbable versions, entry sizes, and counts, but still depends on live kernel memory being coherent. Comments note memory-return-like ambiguity in several places where live state may have changed; stale known-kext entries are cleared but retained to avoid vector invalidation.

## Test/Build Signals
Build signals include generated property headers and successful `lldbPluginDynamicLoaderDarwinKernel` linkage. Runtime signals include finding kernels by each scan path, loading a kernel module at the detected slide, setting the kext notification breakpoint, correctly loading/unloading kext modules after summary changes, and refusing `CanLoadImage` because Darwin kernel image injection is unsafe.
