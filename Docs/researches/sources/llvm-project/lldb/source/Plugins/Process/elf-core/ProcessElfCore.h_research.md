# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/ProcessElfCore.h

## Purpose
Declares the ELF core-file process plugin. The class models an ELF core as a `PostMortemProcess` and stores mappings from virtual memory, note data, threads, AUXV, and NT_FILE records into LLDB process APIs.

## Important APIs and Data Structures
Public APIs include plugin creation/registration, `CanDebug`, `DoLoadCore`, `GetDynamicLoader`, `WillResume`, `IsAlive`, memory reads, `ReadMemoryTags`, `GetImageInfoAddress`, `GetArchitecture`, `GetAuxvData`, `GetCoreFileArgs`, and `GetProcessInfo`. Private structures include `NT_FILE_Entry`, `FileRange`, `VMRangeToFileOffset`, and `VMRangeToPermissions`. Members store the core module, dynamic loader name, thread data, AUXV, memory ranges, tag ranges, NT_FILE entries, UUID map, executable name, and process args.

## Control flow
`DoLoadCore` fills the private maps and vectors. `DoUpdateThreadList` consumes `m_thread_data` to create LLDB threads. Memory and tag reads consume the range maps. OS-specific note parsing is declared as private helper methods.

## Dependencies
The header depends on `PostMortemProcess`, `Args`, `Status`, ELF header definitions, and `RegisterUtilities`. It forward-declares `ThreadData`, which is defined outside this listed file set.

## Integration points
This class is consumed by LLDB plugin registration, `ThreadElfCore`, POSIX dynamic loader code, object-file ELF support, and architecture-specific register contexts that ask the process for architecture and AUXV data.

## Risks
The class stores substantial mutable parse state; repeated or partial `DoLoadCore` calls must not leave inconsistent maps. The misspelled private method name `FindBuidIdInCoreMemory` is part of the local interface and should not be accidentally duplicated under a corrected spelling without updating callers.

## Test/Build Signals
Compile checks should validate all virtual overrides against `PostMortemProcess`. Core-file tests should confirm memory maps, tag maps, AUXV, executable metadata, process args, and thread list behavior.
