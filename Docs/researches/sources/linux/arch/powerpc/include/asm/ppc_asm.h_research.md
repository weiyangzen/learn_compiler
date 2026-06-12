# Research: sources/linux/arch/powerpc/include/asm/ppc_asm.h

## Purpose
Serves as the main PowerPC assembly support header, packaging save/restore macros, ABI-specific symbol and stack helpers, address-loading sequences, translation helpers, and low-level register aliases for hand-written assembly.

## Important APIs/data structures
Major macro families cover GPR/FPR/VR/VSR/EVR save-restore and zeroization, interrupt register sanitization, SMT priority control (`HMT_*`), global symbol emission (`_GLOBAL`, `FUNC_START`), stack-frame construction, PIC and PACA address loading, time-base access, TLB synchronization, physical/virtual address conversion, and `MTMSR*` helpers. The tail of the file also standardizes CR, GPR, and FPR register names for assembly sources.

## Control flow
The header is entirely macro-driven, and config guards pick different implementations for 32-bit versus 64-bit, ELFv1 versus ELFv2, PC-relative kernels, BookE versus Book3S, SMP versus UP, and optional register sanitization. Assembly sources include it to synthesize the right prologue, epilogue, symbol metadata, or address sequence for the current build configuration.

## Dependencies
It depends on assembler context, many architecture config symbols, and numerous offsets and constants supplied by other PowerPC headers. Much of its behavior is only meaningful inside hand-written assembly or inline asm blocks.

## Integration points
This is a foundational dependency for entry code, exception handling, context-switch assembly, PACA access, KVM and MMU helpers, and any PowerPC assembly routine that must obey kernel ABI rules. The register-save macros also mirror data layouts defined in C headers such as `processor.h`.

## Risks
The header encodes ABI and CPU-family details directly into macros, so a small mistake can break stack layout, symbol linkage, register preservation, or exception entry across the entire architecture. Endianness, PC-relative addressing, and feature-specific save areas are especially sensitive because they silently alter macro expansion.

## Test/build signals
Build signals are strong because a large fraction of PowerPC assembly files include this header and will fail quickly on incompatible changes. Runtime confidence requires correct exception entry/exit, context switching, stack unwinding, and address translation behavior across multiple 32-bit and 64-bit platform families.
