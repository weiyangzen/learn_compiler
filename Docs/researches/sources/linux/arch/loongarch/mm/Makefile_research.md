# Research: sources/linux/arch/loongarch/mm/Makefile

## Purpose
This Makefile defines the object composition for the LoongArch memory-management subsystem.

## Important APIs/Data Structures
`obj-y` lists the always-built MM objects such as `init.o`, `cache.o`, `tlb.o`, `fault.o`, `mmap.o`, and `pageattr.o`. Optional additions are guarded by `CONFIG_HIGHMEM`, `CONFIG_HUGETLB_PAGE`, and `CONFIG_KASAN`, with `KASAN_SANITIZE_kasan_init.o := n` explicitly disabling KASAN instrumentation for `kasan_init.o`.

## Control Flow
At build time the file appends architecture MM objects into the kernel build graph based on configuration symbols.

## Dependencies
It depends on the presence of the listed MM implementation files and on configuration options that decide whether highmem, hugetlb, or KASAN-specific pieces are included.

## Integration Points
This file is the build glue for the entire `arch/loongarch/mm/` subtree, including the page-table and fault handlers that KVM’s MMU code conceptually layers on top of.

## Risks
Wrong object lists or instrumentation settings here can break early-memory bring-up or sanitization behavior. The explicit KASAN sanitization override for `kasan_init.o` is likely required for bootstrapping and should not be changed casually.

## Test/Build Signals
The main signals are successful linkage of the architecture MM subsystem and correct config-dependent inclusion of optional MM features.
