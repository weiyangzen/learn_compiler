# Research: sources/linux/arch/mips/include/asm/mach-loongson64/loongson_regs.h

## Purpose
Provides small machine-local inline helpers or accessor macros that translate generic kernel operations into this platform’s register layout, bus semantics, or firmware conventions.

## Important APIs/Data Structures
Declared or inline entry points: `cpu_has_cfg()`, `read_cpucfg()`, `__volatile__()`, `cpu_has_csr()`, `csr_readl()`, `csr_readq()`, `csr_writel()`, `csr_writeq()`, `drdtime()`.
Representative macros/constants: `_LOONGSON_REGS_H_`, `LOONGSON_CFG0`, `LOONGSON_CFG0_PRID`, `LOONGSON_CFG1`, `LOONGSON_CFG1_FP`, `LOONGSON_CFG1_FPREV`, `LOONGSON_CFG1_MMI`, `LOONGSON_CFG1_MSA1`, `LOONGSON_CFG1_MSA2`, `LOONGSON_CFG1_CGP`, `LOONGSON_CFG1_WRP`, `LOONGSON_CFG1_LSX1`.
Direct dependencies pulled in by the header: `linux/types.h`, `linux/bits.h`, `asm/mipsregs.h`, `asm/cpu.h`.

## Control Flow
Control flow stays in the calling code; this header contributes short inline accessors that perform direct reads, writes, byte-lane swizzling, DMA setup, CMOS access, or synthesized register decoding.
The inline accessors wrap custom instruction encodings for CPUCFG and CSR access, so runtime control flow includes capability probing before issuing those instructions.

## Dependencies
Depends on included Linux and MIPS low-level headers for types, I/O primitives, endianness helpers, DMA helpers, or CPU register access.

## Integration Points
Integration points are drivers and architecture code that need a zero-overhead platform adaptation layer. Inclusion usually happens through broader MIPS headers rather than directly from unrelated subsystems.
It integrates with CPU feature probing, hwmon, virtualization, and other Loongson-specific subsystems that need feature bits or CSR-backed device state.

## Risks
Because these helpers are inlined into many call sites, mistakes propagate widely and can be hard to isolate. Risks include wrong address translation, incorrect endianness handling, and stale assumptions about CPU or firmware behavior.

## Test/Build Signals
Build signal is successful inlining and type-checking in all users. Runtime signals come from correct low-level I/O behavior on the target platform, such as working RTC, floppy, CSR, or CPUCFG access.
