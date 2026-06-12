# Research: sources/linux/arch/loongarch/include/asm/addrspace.h

## Purpose
This header defines the LoongArch address-space layout and conversion macros between physical, cached, uncached, and write-combined views. It is a foundational memory-model contract for the architecture.

## Important APIs/Data Structures
Key macros include `PHYS_OFFSET`, `IO_BASE`, `CACHE_BASE`, `UNCACHE_BASE`, `WRITECOMBINE_BASE`, `DMW_PABITS`, `TO_PHYS_MASK`, `HIGHMEM_START`, `TO_PHYS(x)`, `TO_CACHE(x)`, and `TO_UNCACHE(x)`. The definitions vary between 32-bit and 64-bit configurations and encode the direct-mapped window model used by LoongArch.

## Control Flow
There is no runtime control flow, but the preprocessor selects different constant sets depending on bitness and write-combine configuration. Those choices drive later runtime address calculations everywhere else in the architecture.

## Dependencies
The file depends on `<linux/const.h>`, `<linux/sizes.h>`, and `<asm/loongarch.h>` for base constant definitions and CSR encodings. Many other architecture headers and sources assume these macros are authoritative.

## Integration Points
MM code, ACPI and I/O mapping code, and assembly helpers all use this header to translate addresses or choose cached versus uncached aliases. The main Kconfig option for DMW-based ioremap is conceptually tied to the policy expressed here.

## Risks
Address conversion errors are catastrophic because they can map kernel accesses to the wrong memory attributes or wrong physical locations. The bitness split and optional write-combine behavior add maintenance risk because a change must preserve all configuration variants.

## Test/Build Signals
Compile-time coverage is broad because many LoongArch files include this header indirectly. Runtime signals include correct physical-memory access, working I/O remapping, and absence of cache-attribute mismatches.
