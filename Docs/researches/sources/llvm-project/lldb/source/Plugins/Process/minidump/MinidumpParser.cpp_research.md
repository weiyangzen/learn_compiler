# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/MinidumpParser.cpp

## Purpose
Implements low-level parsing and interpretation of minidump files for LLDB. It wraps LLVM's `MinidumpFile` APIs, exposes streams, module/thread/context data, architecture detection, memory lookup, PID extraction, module filtering, and memory-region synthesis.

## Important APIs/data structures
- `MinidumpParser::Create` builds an LLVM `MinidumpFile` over the provided data buffer.
- Stream helpers include `GetData`, `GetStream`, `GetRawStream`, and `GetStreamTypeAsString`.
- Thread/module APIs include `GetThreads`, `GetThreadContext`, `GetThreadContextWow64`, `GetModuleList`, `GetFilteredModuleList`, `GetModuleUUID`, and `GetExceptionStreams`.
- Memory APIs include `PopulateMemoryRanges`, `FindMemoryRange`, `GetMemory`, `GetMemory64Iterator`, `BuildMemoryRegions`, and `GetMemoryRegionInfo`.
- Region-building helpers prefer Linux maps, then MemoryInfoList, then captured MemoryList/Memory64List.

## Control flow
Parser creation validates minidump format through LLVM. Architecture is lazily derived from the SystemInfo stream and cached. Memory ranges are lazily populated from MemoryList and Memory64List, sorted, and queried by address. Module filtering deduplicates module names and, on Linux, uses parsed maps to prefer real executable mappings over read-only mmap copies. Region cache construction follows the most complete source available. WOW64 context retrieval reads the 64-bit TEB from captured memory and follows TLS slot 1 to the 32-bit context.

## Dependencies
Depends on `MinidumpTypes.h`, `NtStructures.h`, `RegisterContextMinidump_x86_32.h`, LLVM `object::MinidumpFile`, LLDB `MemoryRegionInfo`, `ArchSpec`, `UUID`, logs, and Linux `/proc/maps` parsing utilities.

## Integration points
`ProcessMinidump` owns an optional parser and uses it for architecture, threads, exceptions, PID, AUXV, modules, memory reads, and memory-region queries. `ThreadMinidump` receives context bytes extracted here. `GetFilteredModuleList` feeds module loading and placeholder creation.

## Risks
Malformed streams must be handled without crashing; most LLVM parsing failures are logged and converted to empty results. `GetModuleUUID` trusts CodeView ranges from module records, so bounds and signature checks are important. WOW64 extraction depends on captured TEB memory and Windows layout assumptions. Region completeness varies substantially by minidump producer, so fallback region maps may be incomplete.

## Test/build signals
Built by the minidump plugin. Tests should cover valid and malformed streams, Linux map parsing, MemoryInfoList fallback, Memory64List iteration errors, duplicate module filtering, PDB70 and ELF build-id UUID extraction, architecture detection, WOW64 contexts, and direct memory reads.
