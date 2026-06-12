# Research: sources/linux/arch/loongarch/include/asm/io.h

## Purpose
Defines the LoongArch-side contract for MMIO and port I/O accessors. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: early_memremap, early_memunmap, ioremap, iounmap, ioremap_wc, ioremap_cache, mmiowb, __io_aw, virt_to_phys, phys_to_virt
- functions/hooks: early_iounmap, page_to_phys, page_address, valid_phys_addr_range, valid_mmap_phys_addr_range

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as early_iounmap, page_to_phys, page_address, valid_phys_addr_range, valid_mmap_phys_addr_range. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/kernel.h>, <linux/types.h>, <asm/addrspace.h>, <asm/cpu.h>, <asm/page.h>, <asm/pgtable-bits.h>, <asm/string.h>, <asm-generic/io.h>
- configuration toggles referenced directly: CONFIG_ARCH_IOREMAP, CONFIG_KFENCE
- externally provided symbols: early_ioremap, early_iounmap, __kfence_pool, valid_phys_addr_range, valid_mmap_phys_addr_range

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_ARCH_IOREMAP, CONFIG_KFENCE. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
