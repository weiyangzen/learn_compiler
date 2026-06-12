# Research: sources/linux/arch/arm/include/asm/io.h

## Purpose
18-Jun-2000 RMK	Removed virt_to_* and friends definitions 05-Oct-2004 BJD     Moved memory string functions to use void __iomem

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `atomic_io_modify`, `atomic_io_modify_relaxed`, `__raw_writesb`, `__raw_writesw`, `__raw_writesl`, `__raw_readsb`, `__raw_readsw`, `__raw_readsl`, and 25 more.
- Important data structures include structs `resource`, `pci_dev`.
- Notable macros or constants include `__ASM_ARM_IO_H`, `isa_virt_to_bus`, `isa_bus_to_virt`, `__raw_readw`, `__raw_writew`, `__raw_writeb`, `__raw_writel`, `__raw_readb`, and 62 more.
- Extern symbols referenced or declared here include `atomic_io_modify`, `atomic_io_modify_relaxed`, `__arm_ioremap_caller`, `__arm_ioremap_pfn`, `__arm_ioremap_exec`, `__readwrite_bug`, and 12 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_ARM_DMA_MEM_BUFFERABLE`, `CONFIG_PCI`, `CONFIG_PCMCIA`, `CONFIG_NEED_MACH_IO_H`, `CONFIG_MMU`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is concentrated in inline helpers such as `atomic_io_modify`, `atomic_io_modify_relaxed`, `__raw_writesb`, `__raw_writesw`, and 29 more; these paths emit low-level instructions like `strh`, `ldrh`, `strb`, `str`, `ldrb`, `ldr` directly at the call site.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- Direct includes are `linux/string.h`, `linux/types.h`, `asm/byteorder.h`, `asm/page.h`, `asm-generic/pci_iomap.h`, `asm/barrier.h`, `mach/io.h`, `asm-generic/io.h`.
- Struct-level dependencies visible here include `resource`, `pci_dev`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_ARM_DMA_MEM_BUFFERABLE`, `CONFIG_PCI`, `CONFIG_PCMCIA`, `CONFIG_NEED_MACH_IO_H`, `CONFIG_MMU`.

## Integration Points
- Integration is broad and cross-cutting because driver subsystems and core ARM code both depend on these MMIO and I/O-port access rules.
- Key integration hooks visible in this file are `atomic_io_modify`, `atomic_io_modify_relaxed`, `__arm_ioremap_caller`, `__arm_ioremap_pfn`, `__arm_ioremap_exec`, `__readwrite_bug`, `_memcpy_fromio`, `_memcpy_toio`, and 26 more; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Inline assembly is a primary risk area because it assumes specific ARM instruction availability, register conventions, and toolchain behavior.
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `__ASM_ARM_IO_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 5 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
