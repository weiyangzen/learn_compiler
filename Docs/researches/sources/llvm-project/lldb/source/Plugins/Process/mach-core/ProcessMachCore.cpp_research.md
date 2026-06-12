# Research: sources/llvm-project/lldb/source/Plugins/Process/mach-core/ProcessMachCore.cpp

## Purpose
Implements LLDB's Mach-O core-file process plugin. It recognizes `MH_CORE` files, maps core-file segments to process memory, creates core threads, discovers user dyld or kernel images, selects an appropriate dynamic loader, and exposes postmortem process behavior.

## Important APIs/data structures
- Plugin entry points: `LLDB_PLUGIN_DEFINE`, `CreateInstance`, `Initialize`, `Terminate`, `CanDebug`, and `GetPluginDescriptionStatic`.
- Core-load APIs: `DoLoadCore`, `GetDynamicLoader`, `DoUpdateThreadList`, `ReadMemory`, `DoReadMemory`, `DoGetMemoryRegionInfo`, and `GetImageInfoAddress`.
- Range maps: `m_core_aranges` maps VM ranges to core-file offsets; `m_core_range_infos` maps VM ranges to permissions.
- Binary discovery helpers include `LoadBinaryViaLowmemUUID`, `LoadBinariesViaMetadata`, `LoadBinariesViaExhaustiveSearch`, `LoadBinariesAndSetDYLD`, `CheckAddressForDyldOrKernel`, and `CleanupMemoryRegionPermissions`.

## Control flow
Creation first checks the crash file header for a Mach-O `MH_CORE` file. `DoLoadCore` validates the core module/object file, disables JIT, seeds target architecture from an executable if available, builds memory range caches from core sections, discovers binaries from metadata or exhaustive page scans, chooses a dynamic-loader plugin, normalizes permissions, and finalizes target architecture/addressable bits. Thread-list update creates one `ThreadMachCore` per object-file thread context, using metadata thread ids when available. Memory reads translate virtual addresses to file offsets and can continue through adjacent virtual ranges even when file offsets are noncontiguous.

## Dependencies
Depends on LLDB plugin manager, module/object-file APIs, sections, target architecture, memory regions, logs, Mach-O constants, `ObjectFileMachO`, Darwin kernel and macOS DYLD dynamic loaders, static dynamic loader, `PlatformDarwinKernel`, and `ThreadMachCore`.

## Integration points
Registers under plugin name `mach-o-core`. Dynamic loaders call `GetImageInfoAddress` to find the kernel Mach-O header, dyld Mach-O header, or `dyld_all_image_infos`. `ThreadMachCore` calls back through `GetCoreObjectFile`. Target module loading uses UUID/address metadata, low-memory UUID hints, core-file image notes, and fallback placeholder/static loading through existing LLDB mechanisms.

## Risks
Core files can contain both kernel and user-process images; the hard-coded preference currently chooses kernel-style interpretation. Metadata parsing has several fallback paths, and wrong address/UUID interpretation can load the wrong binary or dynamic loader. Permission cleanup intentionally marks non-user regions executable, which helps unwinding but can overstate permissions. Memory-map correctness depends on section sorting/coalescing and accurate file offsets.

## Test/build signals
Built by `lldbPluginProcessMachCore`. Validation should load Mach-O user and kernel core files, inspect memory across noncontiguous file ranges, enumerate thread contexts with metadata ids, verify dynamic-loader selection, and check memory-region permissions and target architecture/addressable-bit setup.
