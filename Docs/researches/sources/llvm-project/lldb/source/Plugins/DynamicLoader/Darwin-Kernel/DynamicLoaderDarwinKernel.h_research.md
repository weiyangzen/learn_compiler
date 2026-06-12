# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Darwin-Kernel/DynamicLoaderDarwinKernel.h

## Purpose
This header declares LLDB's `darwin-kernel` dynamic-loader plugin. The plugin attaches kernel debugging support to Darwin targets by finding the kernel Mach-O image, tracking loaded kext summaries, loading kernel/kext modules into the target, and installing a notification breakpoint for subsequent kext changes.

## Important APIs/data structures
`DynamicLoaderDarwinKernel` derives from `lldb_private::DynamicLoader` and exposes standard plugin entry points: `Initialize`, `Terminate`, `CreateInstance`, `DebuggerInitialize`, `GetPluginNameStatic`, and `GetPluginDescriptionStatic`. Runtime hooks include `DidAttach`, `DidLaunch`, `GetStepThroughTrampolinePlan`, and `CanLoadImage`.

`KextImageInfo` models one kernel or kext image. It stores a name, UUID, memory and file-backed `ModuleSP`s, load address, size, load stop ID, and kernel/kext classification. Its APIs load images from file addresses or memory modules, read a memory module, query Mach-O-derived address size, byte order, and architecture, and log its state.

`OSKextLoadedKextSummaryHeader` models the kernel's loaded-kext summary header, including version, entry size, count, and image-info address. It validates only versions 1 and 2 and computes the in-memory header size by version.

## Control flow
Creation resolves a kernel address through `SearchForDarwinKernel` and constructs the plugin around that load address. `DidAttach` and `DidLaunch` initialize plugin state, then update/load kernel module information. The update path reads the kext summary header, parses kext summaries, updates Mach-O headers/load commands, loads modules when configured, and installs a notification breakpoint. Breakpoint callbacks route through `BreakpointHitCallback` into `BreakpointHit`, which refreshes known kexts.

Kernel discovery is split into strategies: same load address, debug hints, near-PC KASLR search, and exhaustive search. Mach-O header helpers verify candidate addresses and produce UUID/architecture signals.

## Dependencies
The file depends on LLDB core target APIs (`DynamicLoader`, `Process`, `Progress`, `FileSpec`, `UUID`) and Mach-O definitions through `lldb/Host/SafeMachO.h`. It also uses standard containers and `std::recursive_mutex` for synchronized state.

## Integration points
The class integrates with the plugin manager, debugger property initialization, process attach/launch hooks, target module loading, and stoppoint callbacks. Kext summary parsing is tied to Darwin kernel-private structures (`OSKextLoadedKextSummaryHeader` and `OSKextLoadedKextSummary`) and the target's module list.

## Risks
Kernel discovery and kext parsing rely on reading live target memory correctly; wrong address size, byte order, Mach-O magic, or KASLR scan policy can produce false negatives. The plugin caches known kexts and load stop IDs, so stale process stop tracking can hide necessary reloads. Loading memory modules may be expensive, and automatic kext loading is intentionally configurable.

## Test/build signals
This header is a declaration-only file. Build coverage comes from compiling the Darwin kernel dynamic-loader plugin and any implementation that includes it. Useful runtime signals are successful plugin registration, kernel UUID discovery, valid Mach-O header reads, correct kext count parsing, target `ModulesDidLoad` notifications, and notification breakpoint hits after kext load/unload events.
