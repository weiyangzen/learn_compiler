# Research: sources/linux/fs/proc/kcore.c

## Purpose
Implements `/proc/kcore`, an ELF core-file view of kernel virtual memory, including ELF headers, note segments, vmalloc/text/module ranges, RAM ranges, and memory hotplug updates.

## Important APIs/data structures
`kclist_head` stores `struct kcore_list` memory segments guarded by `kclist_lock`. `register_mem_pfn_is_ram()` lets architecture/platform code provide RAM filtering. `kclist_add()` registers init-time segments. `read_kcore_iter()` streams the ELF image. `kcore_proc_ops` exposes read, open, release, and seek operations.

## Control flow
Initialization creates `/proc/kcore`, registers text/vmalloc/module ranges, scans system RAM into kcore segments, and installs a memory hotplug notifier. Open requires `CAP_SYS_RAWIO` and passes lockdown checks, allocates a page bounce buffer, and refreshes RAM segments if needed. Reads emit an ELF header, program headers, notes, then segment data. RAM reads skip offline, poisoned, excluded, and unaccepted pages; inaccessible memory is zero-filled.

## Dependencies
Depends on ELF core definitions, memory hotplug, memblock/resource walking, vmalloc reads, page-offline coordination, capabilities, security lockdown, architecture address translation hooks, and procfs.

## Integration points
Crash/debug tooling reads `/proc/kcore` as an ELF core. Memory hotplug sets `kcore_need_update`, architecture code may register text or PFN filters, and procfs root registration exposes the file.

## Risks
This is a sensitive raw kernel-memory interface, so capability and lockdown checks are critical. Segment list updates and reads must avoid races with memory hotplug/offline pages. Incorrect address translation or segment sizing can expose invalid memory or corrupt the ELF layout.

## Test/build signals
Build coverage should include highmem/non-highmem, sparsemem vmemmap, modules, architecture kcore text, and memory hotplug options. Runtime signals include permission denial without `CAP_SYS_RAWIO`, valid ELF headers from `/proc/kcore`, successful reads across vmalloc/RAM holes, and size updates after memory online/offline.
