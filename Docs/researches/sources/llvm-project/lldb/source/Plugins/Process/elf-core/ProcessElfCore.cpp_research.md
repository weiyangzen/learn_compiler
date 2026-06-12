# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/ProcessElfCore.cpp

## Purpose
Implements LLDB's post-mortem process plugin for ELF core files. It recognizes ELF `ET_CORE` files, loads memory and thread/register data from program headers and note segments, exposes core memory and memory tags, finds executable/module identity, and creates LLDB threads for core-file inspection.

## Important APIs and Data Structures
Key APIs are `CreateInstance`, `CanDebug`, `DoLoadCore`, `ReadMemory`, `DoReadMemory`, `ReadMemoryTags`, `DoGetMemoryRegionInfo`, `ParseThreadContextsFromNoteSegment`, OS-specific note parsers, `GetArchitecture`, `GetAuxvData`, `GetCoreFileArgs`, and `GetProcessInfo`. Data structures include `m_core_aranges`, `m_core_range_infos`, `m_core_tag_ranges`, `m_thread_data`, `m_auxv`, `m_nt_file_entries`, `m_uuids`, `m_executable_name`, and `m_process_args`.

## Control flow
Creation reads the crash file header and accepts only ELF core files, excluding raw FreeBSD kernel vmcores. `DoLoadCore` validates the object file, merges target architecture from the core, sets Unix signals, scans program headers, parses `PT_NOTE` segments into thread data, records `PT_LOAD` memory ranges, records AArch64 MTE tag segments, sorts ranges if needed, normalizes stop signals, extracts build IDs, and attempts to locate or synthesize the main executable module. Reads translate virtual addresses through core range maps to file offsets. Note parsing dispatches by OS to FreeBSD, Linux, NetBSD, or OpenBSD handlers.

## Dependencies
This file depends on LLDB module, target, ABI, dynamic loader, memory region, Unix signal, data buffer, logging, ELF object, placeholder object, POSIX dynamic loader, register utilities, and `ThreadElfCore`. It uses LLVM ELF constants and `llvm::Error`/`Expected`.

## Integration points
It registers as plugin `elf-core`, integrates with `ObjectFileELF` for file data, `DynamicLoaderPOSIXDYLD` for shared-library discovery, `ThreadElfCore` for thread creation, `RegisterUtilities` and architecture register contexts through `ThreadData.notes`, and LLDB memory-tag infrastructure for AArch64 MTE core segments.

## Risks
Parsing is highly format- and OS-specific; note ordering assumptions for Linux/FreeBSD/NetBSD can lose or misassociate thread data if core producers vary. The source copy contains visible duplicate lines/fragments around `ModuleSpec exe_module_spec` and FreeBSD parsing, which are build-risk signals. `IsAlive` returns true for a post-mortem process, so callers must rely on process type/state semantics. Memory tag range checking uses strict range coverage, and off-by-one behavior can reject boundary reads.

## Test/Build Signals
Tests should load Linux, FreeBSD, NetBSD, and OpenBSD core files; validate thread counts, stop signals, PRPSINFO args, AUXV, NT_FILE mappings, executable lookup through `AUXV_AT_PHDR` and `AUXV_AT_ENTRY`, build-id extraction, memory reads across mapped/unmapped regions, memory region permissions, AArch64 MTE tag reads, and unsupported OS errors.
