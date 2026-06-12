# Research: sources/linux/arch/arm64/include/asm/memory.h

## Purpose
Defines the core arm64 kernel virtual-memory layout and address-conversion primitives, including PAGE_OFFSET/PAGE_END geometry, KASAN shadow layout, stack sizing, memory attribute indices, and physical/virtual translation helpers.

## Important APIs/Data Structures
Important interfaces include layout constants such as `PAGE_OFFSET`, `PAGE_END`, `KIMAGE_VADDR`, `MODULES_VADDR`, `VMEMMAP_START`, `PCI_IO_START`, stack-size constants, memory type indices `MT_*` and `MT_S2_*`, `read_tcr()`, `vabits_actual`, `PHYS_OFFSET`, `kaslr_offset()`, tag helpers like `untagged_addr()`, `__tag_set()`, MTE/KASAN hooks, address translators `virt_to_phys()`, `phys_to_virt()`, `__pa`, `__va`, `virt_to_page()`, `page_to_virt()`, and `virt_addr_valid()`.

## Control Flow
The header first lays out the high-level TTBR1 virtual map, then conditionally carves out KASAN shadow space and adjusts thread stack sizing. Later it defines memory-type encodings for stage-1 and stage-2 mappings, derives the actual VA bit width when 52-bit VA support is configured, and finally implements the critical address translation logic that distinguishes linear-map addresses from kernel-image addresses. Tagging helpers normalize top-byte tags before translation and optionally reapply KASAN tags on page-to-virt conversions.

## Dependencies
Depends on page-size definitions, boot/link symbols, cpufeature and sysreg helpers, optional KASAN/MTE support, and the generic memory-model include for PFN conversions.

## Integration Points
This is one of the foundational arm64 memory headers. MMU setup, module placement, KASAN/MTE, direct-map logic, page allocator helpers, KVM stage-2 attributes, and countless address translation sites all rely on it.

## Risks
Any drift here can destabilize the whole architecture. Layout mistakes break address-space partitioning; translation mistakes corrupt physical accesses; tag handling bugs can mis-handle user pointers or KASAN/MTE metadata; and stage-2 memory type constants must stay aligned with the architecture and KVM code.

## Test/Build Signals
Signals are broad: successful boots across VA/page-size configs, correct KASAN and MTE behavior, valid module and vmemmap placement, and absence of address-translation faults in core MM paths.
