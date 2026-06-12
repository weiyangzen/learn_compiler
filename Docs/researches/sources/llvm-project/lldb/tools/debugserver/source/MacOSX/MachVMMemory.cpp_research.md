# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachVMMemory.cpp

## Purpose
`MachVMMemory.cpp` implements debugserver's Darwin task-memory operations: page-size discovery, memory reads/writes, memory-region reporting, memory tags, dirty-page collection, and process/host memory profiling.

## Important APIs and Data Structures
`MachVMMemory` stores cached `m_page_size` and the last `DNBError m_err`. It uses `MachVMRegion` for region metadata and temporary protection changes. Major APIs are `PageSize`, `Read`, `Write`, `WriteRegion`, `GetMemoryRegionInfo`, `GetMemoryTags`, and `GetMemoryProfile`. The helper `get_dirty_pages` returns a vector of dirty page addresses using `mach_vm_page_range_query`.

## Control Flow
`PageSize` first tries `task_info(TASK_VM_INFO)` page-size data for a live task, then falls back to `host_page_size`. `Read` loops page by page using `mach_vm_read`, copies returned VM memory into the caller buffer, and deallocates the temporary Mach allocation. `Write` walks regions with `MachVMRegion::GetRegionForAddress`, limits writes to region boundaries, temporarily requests read/write protections, then delegates to `WriteRegion`. `WriteRegion` uses `mach_vm_write` in page-limited chunks and flushes instruction/data cache attributes on non-x86 targets. `GetMemoryRegionInfo` fills valid-region details or synthesizes an unmapped region up to the next mapping. `GetMemoryTags` batches 16-byte tag-granule pointers through `mach_vm_update_pointers_with_remote_tags`.

## Dependencies
The implementation depends on Mach VM APIs, `MachVMRegion`, `DNBLog`, `DNBError`, `sysctlbyname`, `dlsym`, optional `memorystatus_control` under `WITH_FBS` or `WITH_BKS`, and DNB memory/profile types.

## Integration Points
This file backs LLDB remote memory read/write packets, memory-region queries, memory-tag packets, and profiling requests. `MachVMRegion` provides region bounds, permissions, flags, and type classification used by `DNBRegionInfo`.

## Risks
`GetMemoryTags` asserts that the dynamically resolved function exists, so it can abort on unsupported runtimes despite the availability comments. Dirty-page querying uses global `vm_page_size` rather than the per-task cached page size. `Write` changes protections and relies on `MachVMRegion` destruction/clearing for restoration. `GetMemoryProfile` largely ignores return codes from `host_statistics64` and `task_info` except for selective fields.

## Test and Build Signals
Build requires Darwin Mach VM headers and optional platform memory-status headers when enabled. Tests should cover cross-page reads/writes, writes to read-only but copy-on-write regions, unmapped region size synthesis, MTE memory-tag reads on supporting OS versions, and memory profile fields under different scan flags.
