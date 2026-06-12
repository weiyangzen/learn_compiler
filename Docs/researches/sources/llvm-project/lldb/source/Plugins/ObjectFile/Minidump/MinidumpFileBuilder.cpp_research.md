# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Minidump/MinidumpFileBuilder.cpp

## Purpose
`MinidumpFileBuilder.cpp` implements Linux-oriented minidump file writing for LLDB core-save operations. It snapshots process metadata, modules, threads, register contexts, exception state, Linux proc-file streams, and selected memory ranges into the Microsoft minidump layout.

## Important APIs and Data Structures
The main implementation type is `MinidumpFileBuilder`. Important public methods are `AddHeaderAndCalculateDirectories`, `AddSystemInfo`, `AddModuleList`, `AddThreadList`, `AddExceptions`, `AddMemoryList`, `AddMiscInfo`, `AddLinuxFileStreams`, `DumpFile`, and `DeleteFile`. Helper APIs include `WriteString` for UTF-16 minidump strings, `getModuleFileSize`, register readers, `GetThreadContext_x86_64`, `GetThreadContext_ARM64`, and the local `ArchThreadContexts` union wrapper. The code writes `llvm::minidump` structures such as `Header`, `Directory`, `SystemInfo`, `Module`, `Thread`, `ExceptionStream`, `MemoryDescriptor`, `MemoryListHeader`, `Memory64ListHeader`, and `MemoryDescriptor_64`.

## Control flow
The builder reserves space for the header and directory table, counts expected streams, seeks past reserved bytes, and immediately records an LLDB-generated stream. It appends system info, modules, misc info, thread records, Linux file streams, exceptions, and memory lists into `m_data`, flushing to disk when the buffer exceeds 128 MiB. Thread records initially contain empty stack descriptors; `AddMemoryList` writes stack ranges first into a 32-bit `MemoryList`, writes remaining ranges into a `Memory64List`, then calls `FixThreadStacks` to patch thread stack descriptors in place. `DumpFile` flushes remaining data and rewrites the header and directory table at the front.

## Dependencies
The file depends on LLDB `Process`, `ThreadList`, `RegisterContext`, `Target`, `ModuleList`, `MemoryRegionInfo`, `SaveCoreOptions`, `Progress`, and `DataBufferHeap`, plus LLVM minidump format definitions, UTF conversion, endian wrappers, and target triples. It also depends on process-minidump register context definitions for x86_64 and ARM64.

## Integration points
`ObjectFileMinidump::SaveCore` drives this builder. `SaveCoreOptions::GetMemoryRegionsToSave` controls memory selection, `Process::CalculateCoreFileThreadList` controls saved threads, and `Process::ReadMemoryInChunks` supplies memory contents. The resulting file is the final artifact consumed by minidump readers outside this plugin.

## Risks
Directory count is precomputed with a large buffer; undercounting still causes failure. Minidump thread stack descriptors require 32-bit RVAs, so excessive stack data before the 4 GiB boundary aborts the dump. Partial memory reads are best effort for range data but fatal for unexpected address sequencing or write failures. Register support is limited to x86_64 and AArch64. Linux proc-file streams are host-path based and may be unavailable or empty.

## Test/Build Signals
Build signals include successful compilation against LLVM minidump structs and LLDB process APIs. Runtime tests should save minidumps for Linux x86_64 and AArch64 processes, verify stream directories, validate UTF-16 strings, confirm thread contexts and exception streams, exercise stack-only and larger memory styles, and inspect behavior for unreadable memory ranges and missing `/proc` files.
