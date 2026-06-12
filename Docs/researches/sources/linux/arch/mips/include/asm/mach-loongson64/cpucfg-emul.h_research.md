# Research: sources/linux/arch/mips/include/asm/mach-loongson64/cpucfg-emul.h

## Purpose
Provides small machine-local inline helpers or accessor macros that translate generic kernel operations into this platform’s register layout, bus semantics, or firmware conventions.

## Important APIs/Data Structures
Key structures: `struct cpuinfo_mips`.
Declared or inline entry points: `loongson3_cpucfg_synthesize_data()`, `loongson3_cpucfg_emulation_enabled()`, `loongson3_cpucfg_read_synthesized()`.
Representative macros/constants: `_ASM_MACH_LOONGSON64_CPUCFG_EMUL_H_`, `LOONGSON_FPREV_MASK`.
Direct dependencies pulled in by the header: `asm/cpu-info.h`, `loongson_regs.h`.

## Control Flow
Control flow stays in the calling code; this header contributes short inline accessors that perform direct reads, writes, byte-lane swizzling, DMA setup, CMOS access, or synthesized register decoding.
Callers synthesize CPUCFG data once per CPU, test whether emulation is enabled, and then route read requests through `loongson3_cpucfg_read_synthesized()` for selects unsupported by older hardware.

## Dependencies
Depends on included Linux and MIPS low-level headers for types, I/O primitives, endianness helpers, DMA helpers, or CPU register access.

## Integration Points
Integration points are drivers and architecture code that need a zero-overhead platform adaptation layer. Inclusion usually happens through broader MIPS headers rather than directly from unrelated subsystems.

## Risks
Because these helpers are inlined into many call sites, mistakes propagate widely and can be hard to isolate. Risks include wrong address translation, incorrect endianness handling, and stale assumptions about CPU or firmware behavior.

## Test/Build Signals
Build signal is successful inlining and type-checking in all users. Runtime signals come from correct low-level I/O behavior on the target platform, such as working RTC, floppy, CSR, or CPUCFG access.
