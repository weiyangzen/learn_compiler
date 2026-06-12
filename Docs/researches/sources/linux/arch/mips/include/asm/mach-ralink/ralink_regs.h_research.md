# Research: sources/linux/arch/mips/include/asm/mach-ralink/ralink_regs.h

## Purpose
Provides small machine-local inline helpers or accessor macros that translate generic kernel operations into this platform’s register layout, bus semantics, or firmware conventions.

## Important APIs/Data Structures
Named enums: `enum ralink_soc_type`.
Declared or inline entry points: `rt_sysc_w32()`, `rt_sysc_r32()`, `__raw_readl()`, `rt_sysc_m32()`, `rt_memc_w32()`, `rt_memc_r32()`.
Representative macros/constants: `_RALINK_REGS_H_`.
Direct dependencies pulled in by the header: `linux/io.h`.

## Control Flow
Control flow stays in the calling code; this header contributes short inline accessors that perform direct reads, writes, byte-lane swizzling, DMA setup, CMOS access, or synthesized register decoding.

## Dependencies
Depends on included Linux and MIPS low-level headers for types, I/O primitives, endianness helpers, DMA helpers, or CPU register access.

## Integration Points
Integration points are drivers and architecture code that need a zero-overhead platform adaptation layer. Inclusion usually happens through broader MIPS headers rather than directly from unrelated subsystems.

## Risks
Because these helpers are inlined into many call sites, mistakes propagate widely and can be hard to isolate. Risks include wrong address translation, incorrect endianness handling, and stale assumptions about CPU or firmware behavior.

## Test/Build Signals
Build signal is successful inlining and type-checking in all users. Runtime signals come from correct low-level I/O behavior on the target platform, such as working RTC, floppy, CSR, or CPUCFG access.
