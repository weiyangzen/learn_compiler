# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachVMMemory.h

## Purpose
`MachVMMemory.h` declares the task-memory helper used by debugserver for Darwin inferior memory access, region inspection, tag retrieval, and memory profiling.

## Important APIs and Data Structures
The public API includes `Read`, `Write`, `PageSize`, `GetMemoryRegionInfo`, `GetMemoryTags`, and `GetMemoryProfile`. Protected helpers are `MaxBytesLeftInPage` and `WriteRegion`. The persistent state is `vm_size_t m_page_size`, used as a cache, and `DNBError m_err`, used to store and log Mach failures.

## Control Flow
Callers generally invoke public operations with a Mach `task_t`. Reads and writes are expected to be chunked by page and region in the implementation. `GetMemoryRegionInfo` fills a `DNBRegionInfo`, while `GetMemoryProfile` updates caller-provided references according to a `DNBProfileDataScanType` bitmask.

## Dependencies
The header includes `DNBDefs.h`, `DNBError.h`, and `<mach/mach.h>`. It relies on DNB aliases such as `nub_addr_t`, `nub_size_t`, `nub_bool_t`, `DNBRegionInfo`, and `DNBProfileDataScanType`, plus Mach types including `task_t`, `vm_statistics64_data_t`, and `task_basic_info`.

## Integration Points
`MachProcess` and debugserver packet handlers use this class as the boundary between LLDB protocol operations and Mach VM calls. `MachVMRegion` is an implementation dependency for write protection and region metadata, even though the header only exposes DNB-facing data types.

## Risks
The object caches one page size, so using the same instance against tasks with different effective page sizes could be misleading. Error state is stored on the object rather than returned by all APIs, so callers mostly infer failures from short counts or boolean results. `GetMemoryProfile` takes many output references, making partial-update behavior important.

## Test and Build Signals
Header compilation validates DNB and Mach type availability. Behavioral tests should verify zero-length/null-buffer handling, page-boundary sizing, region-info population, and memory profile flag combinations.
