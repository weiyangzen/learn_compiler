# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/Perf.h

## Purpose
`Perf.h` declares LLDB's Linux `perf_event_open` wrapper used by process-linux tracing features, especially high-bandwidth tracing such as Intel PT and context-switch tracing. It centralizes perf file-descriptor lifetime, mmap lifetime, metadata/data/AUX buffer access, ioctl enable/disable state, and timestamp conversion discovery.

## Important APIs/data structures
The `resource_handle::MmapDeleter` and `FileDescriptorDeleter` RAII helpers are custom deleters for `std::unique_ptr` aliases `MmapUP` and `FileDescriptorUP`. `PerfEvent` owns a perf fd, a metadata/data mmap, an AUX mmap, and an `m_enabled` state flag. Public APIs include two `Init` overloads, `MmapMetadataAndBuffers`, `GetMetadataPage`, `GetDataBuffer`, `GetAuxBuffer`, `GetReadOnlyAuxBuffer`, `GetReadOnlyDataBuffer`, `DisableWithIoctl`, `EnableWithIoctl`, `GetEffectiveDataBufferSize`, and `IsEnabled`. Free functions create a context-switch perf event and load `LinuxPerfZeroTscConversion` parameters.

## Control flow
Callers construct events through `PerfEvent::Init`, then mmap metadata/data and optional AUX buffers before reading buffer views. Read-only buffer extraction pauses the perf event, linearizes kernel circular buffers, and restores collection state. Private helpers split mapping into metadata/data and AUX operations and wrap `mmap` errors with buffer-specific messages. Context-switch tracing creation is exposed as a convenience builder around a configured perf event.

## Dependencies
The file depends on Linux kernel perf ABI headers, LLDB scalar types, trace packet data structures from `TraceIntelPTGDBRemotePackets.h`, and LLVM `Expected`/`Error`. It also assumes POSIX fd/mmap behavior implemented in the corresponding source file.

## Integration points
This is the low-level perf substrate for Linux process plugins and trace collection code. Consumers use `ArrayRef<uint8_t>` views and `perf_event_mmap_page` metadata rather than owning raw mappings. The timestamp conversion helper connects perf metadata to Intel PT remote packet fields.

## Risks
Correctness depends on page-count power-of-two constraints, fd lifetime, mmap offset/size calculations, and avoiding races while reading overwrite-mode buffers. Calling accessors before successful mmap is explicitly unsafe. `m_enabled` mirrors ioctl state and can diverge if external code manipulates the fd.

## Test/build signals
Build coverage requires Linux perf headers and LLDB trace packet headers. Functional signals should include perf event creation failures, zero-data-page metadata mappings, AUX-only mappings, read-only circular buffer wraparound, ioctl enable/disable idempotence, and context-switch event grouping.
