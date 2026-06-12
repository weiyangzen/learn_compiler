# Research: sources/linux/include/trace/events/fs_dax.h

## Purpose
This header defines the `fs_dax` trace system for filesystem DAX page-table fault and writeback paths. It traces PMD and PTE fault entry/exit, hole loading and fallback, PFN insertion, and DAX writeback ranges.

## Important APIs/data structures
Trace event classes use `struct inode`, `struct vm_fault`, `struct folio`, page offsets, and fault result flags. PMD fault events are `dax_pmd_fault` and `dax_pmd_fault_done`; PMD hole events are `dax_pmd_load_hole` and `dax_pmd_load_hole_fallback`; PTE fault events are `dax_pte_fault`, `dax_pte_fault_done`, `dax_load_hole`, `dax_insert_pfn_mkwrite_no_entry`, and `dax_insert_pfn_mkwrite`; writeback events are `dax_writeback_range`, `dax_writeback_range_done`, and `dax_writeback_one`.

## Control flow
Fault events snapshot device/inode identity, VMA start/end, shared/private state, fault address, fault flags, page offset, max page offset for PMD faults, and result flags. PMD hole events record the zero folio and radix entry used for hole insertion or fallback. Writeback range events record start/end page indexes; `dax_writeback_one` records a specific pgoff and page length.

## Dependencies
The header includes `<linux/tracepoint.h>` and depends on DAX fault callers providing full definitions for `struct inode`, `struct vm_fault`, `struct vm_area_struct`, and `struct folio`. It uses `FAULT_FLAG_TRACE`, `VM_FAULT_RESULT_TRACE`, `VM_SHARED`, and device major/minor formatting.

## Integration points
Filesystem DAX fault and writeback code emits these events to debug direct-access mappings, huge-page versus PTE fault handling, hole insertion, PFN write faults, and persistent-memory writeback ranges.

## Risks
Fault tracepoints can run in latency-sensitive memory-management paths. They expose virtual addresses, inode/device IDs, and internal radix/folio pointers. Consumers must interpret flags in the context of the kernel's VM fault flag definitions.

## Test/build signals
Build with DAX and tracing enabled to validate VM/DAX type dependencies. Runtime checks should enable `fs_dax:*` on a DAX-capable filesystem, exercise mmap reads/writes, page faults, PMD-sized mappings and fallback, hole loads, mkwrite faults, fsync/writeback, and verify matching enter/done pairs.
