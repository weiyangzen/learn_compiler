# Research: sources/linux/arch/s390/kernel/crash_dump.c

## Purpose
This file implements the s390 crash-dump and `/proc/vmcore` support paths, including old-memory access, CPU register save-area handling, and ELF core-header generation for kdump and dump environments.

## Important APIs/data structures
The central persistent structure is `struct save_area`, stored in the `dump_save_areas` list. Important exported APIs include `save_area_alloc()`, `save_area_boot_cpu()`, `save_area_add_regs()`, `save_area_add_vxrs()`, `copy_oldmem_kernel()`, `copy_oldmem_page()`, `remap_oldmem_pfn_range()`, `is_kdump_kernel()`, `elfcorehdr_alloc()`, `elfcorehdr_free()`, `elfcorehdr_read()`, and `elfcorehdr_read_notes()`. Internal helpers cover note generation (`nt_*`), program-header construction, memory-range enumeration, and vmcoreinfo extraction.

## Control flow
Crash setup first records per-CPU state into `save_area` entries. Read-side old-memory access goes through `copy_oldmem_iter()`, which distinguishes HSA-backed dump data from swapped crashkernel “oldmem” mappings and copies via the appropriate real-memory helper. For `/proc/vmcore`, `elfcorehdr_alloc()` detects whether a dump environment exists, configures the oldmem memblock view, counts memory chunks and CPU notes, allocates a header buffer, builds the ELF header and PT_NOTE/PT_LOAD program headers, fills CPU notes from `save_area` entries, adds vmcoreinfo, and publishes the resulting header pointer/size.

## Dependencies
It depends on crash-dump core code, memblock, ELF note/layout support, lowcore and register-save offsets, IPL and SCLP dump metadata, old-memory access helpers, vector/FPU state support, and optional device-RAM vmcore support.

## Integration points
This file is the s390-specific backend for kdump, stand-alone dump, `/proc/vmcore`, and tooling that consumes ELF core notes. It also integrates with early dump save-area setup and old-kernel vmcoreinfo discovery via lowcore/os_info.

## Risks
This is highly sensitive code that runs in crash contexts. Risks include bad old-memory remapping, inconsistent CPU-note sizing, stale vmcoreinfo discovery, and incorrect handling of HSA vs crashkernel memory. Any note/header mismatch breaks downstream crash analysis tools.

## Test/build signals
There are no local tests. Build confidence comes from `CONFIG_CRASH_DUMP` and `CONFIG_VMCORE_INFO` integration. Runtime validation depends on successful kdump capture, readable `/proc/vmcore`, and analyzable ELF notes in crash tools.
