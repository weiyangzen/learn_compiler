# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Minidump/MinidumpFileBuilder.h

## Purpose
This header declares `MinidumpFileBuilder`, the stateful writer used to construct a minidump core file from a live LLDB process. It documents the high-level minidump emission order and the distinction between 32-bit memory descriptors and `Memory64List` handling.

## Important APIs and Data Structures
The public API is a staged writer: `AddHeaderAndCalculateDirectories`, `AddSystemInfo`, `AddModuleList`, `AddThreadList`, `AddExceptions`, `AddMemoryList`, `AddMiscInfo`, `AddLinuxFileStreams`, `DumpFile`, and `DeleteFile`. The standalone `WriteString` helper writes length-prefixed UTF-16 strings. Private state includes `m_directories`, `m_thread_by_range_end`, `m_data`, `m_process_sp`, `m_expected_directories`, `m_saved_data_size`, `m_thread_list_start`, `m_tid_to_reg_ctx`, `m_core_file`, and copied `SaveCoreOptions`.

## Control flow
The class expects callers to first reserve header/directory space, then add small metadata streams, thread streams, exception streams, and finally memory streams. Memory emission may flush buffered data to disk, and the final `DumpFile` call backfills header and directories. Private helpers add directories, calculate current data end offsets, flush buffered data, read memory in chunks, write 32-bit and 64-bit memory lists, patch stack descriptors, and dump header/directory tables.

## Dependencies
The header depends on LLDB process, target, save-core, progress, data-buffer, status, and file abstractions. It uses LLVM minidump definitions and LLVM object minidump declarations for stream and descriptor types. Standard containers include vectors, unordered maps, maps, variants, and pairs.

## Integration points
`ObjectFileMinidump.cpp` owns the builder lifecycle and calls these methods in the intended order. The class integrates with LLDB `Process` and `SaveCoreOptions` to derive threads, memory ranges, modules, and output style, and with `lldb::FileUP` for output file mutation.

## Risks
The class is non-copyable because it owns file state and mutable stream offsets; accidental reordering of method calls can produce invalid minidumps. The header explicitly notes that memory streams must be last because many RVAs are 32-bit. The copied `SaveCoreOptions` means later caller-side changes will not affect an active builder.

## Test/Build Signals
Compile-time signals are matching definitions in `MinidumpFileBuilder.cpp` and available LLVM minidump structs. Behavioral tests should call the public stages through `ObjectFileMinidump::SaveCore`, inspect final header/directory backpatching, and cover buffer flushing, stack fixups, deletion on failure, and 32-bit versus 64-bit memory list selection.
