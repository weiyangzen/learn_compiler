# Research: sources/linux/fs/proc/vmcore.c

## Purpose
`vmcore.c` exposes the previous kernel's crash dump as `/proc/vmcore`. It builds a synthetic ELF core file from the crash kernel's ELF headers, saved note segments, PT_LOAD memory ranges, optional device dumps, and optional callback-provided device RAM ranges.

## Important APIs/Data Structures
Important exported APIs are `read_from_oldmem()`, `register_vmcore_cb()`, `unregister_vmcore_cb()`, `vmcore_add_device_dump()`, and `vmcore_cleanup()`. Core state lives in `vmcore_list`, `elfcorebuf`, `elfnotes_buf`, `vmcore_size`, `proc_vmcore`, `vmcore_cb_list`, and optional `vmcoredd_list`. Device-dump support uses `struct vmcoredd_node`; callback support uses `struct vmcore_cb` from the included crash-dump interfaces. The proc entry is driven by `vmcore_proc_ops`.

## Control Flow
`vmcore_init()` asks architecture code for an ELF core header, verifies usability, parses either ELF32 or ELF64 headers, creates `/proc/vmcore`, and records the computed size. Parsing merges multiple PT_NOTE headers into one note segment, copies notes into `elfnotes_buf`, converts PT_LOAD offsets into proc-file offsets, and builds `vmcore_list`. Reads flow through `read_vmcore()` to `__read_vmcore()`, which serves ELF headers, device dumps, notes, and old memory ranges in file order. On MMU builds, `mmap_vmcore()` maps the same layout through direct PFN remaps, vmalloc remaps, or fault-based reads on s390. Device dump and device RAM additions update program headers, range offsets, and `proc_vmcore->size` before the file is opened.

## Dependencies
The file depends on procfs, ELF/core definitions, crash-dump globals, old-memory copy/remap hooks, SRCU, lists, vmalloc/page mapping, memory encryption checks, and optional `CONFIG_PROC_VMCORE_DEVICE_DUMP`, `CONFIG_PROC_VMCORE_DEVICE_RAM`, `CONFIG_MMU`, and `CONFIG_S390` paths.

## Integration Points
It integrates with architecture weak hooks (`elfcorehdr_*`, `copy_oldmem_page_encrypted()`, `remap_oldmem_pfn_range()`), `/proc`, crash dump command-line state, pfn filtering callbacks, and optional device dump producers. `pfn_is_ram()` lets registered callbacks replace non-RAM pages with zeros in reads and mappings.

## Risks
The code is sensitive to malformed ELF program headers, oversized or unterminated note segments, offset recalculation mistakes, concurrent callback/dump registration after open, and page-alignment assumptions for mmap. Error cleanup is important because ELF buffers, note buffers, vmcore ranges, and device-dump vmalloc buffers have different lifetimes.

## Test/Build Signals
Build coverage depends on `CONFIG_PROC_VMCORE`, MMU, s390, device-dump, and device-RAM combinations. Runtime signals include `/proc/vmcore` creation, correct `proc_vmcore->size`, readable ELF headers, successful mmap where supported, warnings about unsane ELF headers, and refusal to add device dumps after the file is open.
