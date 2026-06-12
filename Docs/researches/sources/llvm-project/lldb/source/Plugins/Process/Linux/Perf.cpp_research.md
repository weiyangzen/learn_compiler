# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/Perf.cpp

## Purpose
This file implements Linux perf-event helpers used by LLDB's process plugin, especially tracing support. It wraps `perf_event_open`, mmap-managed perf buffers, enable/disable ioctls, TSC conversion metadata loading, and context-switch trace event creation.

## Important APIs/data structures
Important functions and methods include `LoadPerfTscConversionParameters`, `PerfEvent::Init`, `DoMmap`, `MmapMetadataAndDataBuffer`, `MmapAuxBuffer`, `MmapMetadataAndBuffers`, `GetMetadataPage`, `GetDataBuffer`, `GetAuxBuffer`, read-only buffer extraction, `EnableWithIoctl`, `DisableWithIoctl`, `GetEffectiveDataBufferSize`, and `CreateContextSwitchTracePerfEvent`. Important structures are `perf_event_attr`, `perf_event_mmap_page`, `LinuxPerfZeroTscConversion`, and RAII deleters in `resource_handle`.

## Control flow
`PerfEvent::Init` opens a perf fd with optional pid, cpu, group fd, and flags. Mapping first creates the metadata/data mmap, validates power-of-two page counts, and optionally maps an AUX buffer using metadata offsets. Read-only data and AUX extraction temporarily disables the event, copies ring-buffer contents in wrapped order, and re-enables the event if it was previously enabled. Context-switch tracing configures a software event with TID/time samples and a 32 KiB data buffer.

## Dependencies
The file depends on `Perf.h`, `ProcessPOSIXLog`, LLVM error/format/math utilities, `llvm::MemoryBuffer`, Linux perf headers, `ioctl`, `mmap`, `syscall`, and `unistd`.

## Integration points
Intel PT and Linux tracing code use `PerfEvent` to collect metadata, data, AUX trace buffers, and context-switch records. TSC conversion parameters support timestamp normalization from perf metadata.

## Risks
Perf ABI availability is kernel-dependent; several paths return errors or become unreachable when `PERF_ATTR_SIZE_VER5` or Linux 3.12 support is absent. Ring-buffer copy logic assumes read-only mappings and does not update tail pointers. AUX buffer wrapping cannot reveal how many times the buffer wrapped.

## Test/build signals
Build signals include availability of Linux perf headers and version macros. Runtime signals include perf-event open failures, mmap errors, enable/disable ioctl errors, context-switch trace buffer creation, and timestamp conversion support via `cap_user_time` and `cap_user_time_zero`.
