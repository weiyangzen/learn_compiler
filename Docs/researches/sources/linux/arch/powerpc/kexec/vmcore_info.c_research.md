# Research: sources/linux/arch/powerpc/kexec/vmcore_info.c

## Purpose
This file contributes PowerPC-specific metadata to vmcoreinfo so crash analysis tools can interpret a dumped kernel correctly. It records where core memory-topology and MMU-description symbols live and appends runtime flags such as radix enablement and KASLR offset.

## Important APIs/data structures
The only function is `arch_crash_save_vmcoreinfo()`. It emits vmcoreinfo records through `VMCOREINFO_SYMBOL`, `VMCOREINFO_LENGTH`, `VMCOREINFO_STRUCT_SIZE`, `VMCOREINFO_OFFSET`, and `vmcoreinfo_append_str()`. It references structures like `vmemmap_backing`, `mmu_psize_def`, and `cpu_spec`.

## Control flow
The function is straight-line and entirely compile-time gated. Under `CONFIG_NUMA` it publishes `node_data`; without NUMA it publishes `contig_page_data`. On `CONFIG_PPC64 && CONFIG_SPARSEMEM_VMEMMAP` it emits vmemmap and page-size-definition layout details. It always publishes `cur_cpu_spec` feature offsets and appends textual records for `RADIX_MMU` and `KERNELOFFSET`.

## Dependencies
The implementation depends on generic vmcore infrastructure from `<linux/vmcore_info.h>` and PowerPC MMU allocation declarations from `<asm/pgalloc.h>`. It also depends on runtime helpers `early_radix_enabled()` and `kaslr_offset()`.

## Integration points
The crash dump path calls `arch_crash_save_vmcoreinfo()` when preparing vmcore metadata. External debuggers and kernel crash tools consume the emitted symbol names, sizes, offsets, and string records to parse dumped memory on PowerPC systems.

## Risks
This file is small but brittle: stale offsets or omitted symbols break postmortem tooling rather than causing immediate kernel failures. The compile-time gating means a field can silently disappear from vmcoreinfo when configuration changes, which matters for offline analyzers expecting a given record.

## Test/build signals
Build signals are the `CONFIG_NUMA`, `CONFIG_PPC64`, and `CONFIG_SPARSEMEM_VMEMMAP` combinations. Runtime validation is the presence of the expected vmcoreinfo keys in a crash dump, especially `NUMBER(RADIX_MMU)` and `KERNELOFFSET`. There are no in-file tests; the observable contract is the serialized vmcoreinfo content.
