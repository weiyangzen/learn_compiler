# Research: sources/linux/arch/s390/include/asm/tlbflush.h

## Purpose

Declares the concrete s390 TLB flush entry points and local/remote invalidation helpers.

## Important APIs/Data Structures

- Key macros/constants: `_S390_TLBFLUSH_H`, `flush_tlb_all()`, `flush_tlb_page(vma, addr)`.
- Direct dependencies pulled into the interface: `<linux/cpufeature.h>`, `<linux/mm.h>`, `<linux/sched.h>`, `<asm/processor.h>`, `<asm/machine.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/cpufeature.h>`, `<linux/mm.h>`, `<linux/sched.h>`, `<asm/processor.h>`, `<asm/machine.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. The header also depends on the compiler accepting the embedded s390 inline-assembly constraints and on surrounding asm helper macros remaining consistent.

## Integration Points

It integrates with the memory-management and early-boot layers, shaping how generic MM and linker code specialize their behavior for s390.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 121 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
