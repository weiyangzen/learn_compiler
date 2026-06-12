# Research: sources/linux/arch/mips/include/asm/mach-cavium-octeon/mangle-port.h

## Purpose
Provides small machine-local inline helpers or accessor macros that translate generic kernel operations into this platform’s register layout, bus semantics, or firmware conventions.

## Important APIs/Data Structures
Declared or inline entry points: `__should_swizzle_bits()`, `__should_swizzle_addr()`.
Representative macros/constants: `__ASM_MACH_GENERIC_MANGLE_PORT_H`, `__swizzle_addr_b`, `__swizzle_addr_w`, `__swizzle_addr_l`, `__swizzle_addr_q`, `__should_swizzle_bits`, `ioswabb`, `__mem_ioswabb`, `ioswabw`, `__mem_ioswabw`, `ioswabl`, `__mem_ioswabl`.
Direct dependencies pulled in by the header: `asm/byteorder.h`.

## Control Flow
Control flow stays in the calling code; this header contributes short inline accessors that perform direct reads, writes, byte-lane swizzling, DMA setup, CMOS access, or synthesized register decoding.

## Dependencies
Depends on included Linux and MIPS low-level headers for types, I/O primitives, endianness helpers, DMA helpers, or CPU register access.

## Integration Points
Integration points are drivers and architecture code that need a zero-overhead platform adaptation layer. Inclusion usually happens through broader MIPS headers rather than directly from unrelated subsystems.

## Risks
Because these helpers are inlined into many call sites, mistakes propagate widely and can be hard to isolate. Risks include wrong address translation, incorrect endianness handling, and stale assumptions about CPU or firmware behavior.
Endianness and byte-lane policies must match the host bus; otherwise drivers may appear to work for byte accesses while corrupting wider I/O operations or raw transfer paths.

## Test/Build Signals
Build signal is successful inlining and type-checking in all users. Runtime signals come from correct low-level I/O behavior on the target platform, such as working RTC, floppy, CSR, or CPUCFG access.
