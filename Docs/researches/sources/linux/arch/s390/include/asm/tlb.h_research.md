# Research: sources/linux/arch/s390/include/asm/tlb.h

## Purpose

Provides the s390 tlb-gather hooks and batched invalidation bookkeeping used by generic MM teardown paths.

## Important APIs/Data Structures

- Primary data structures: `struct encoded_page`.
- Key macros/constants: `_S390_TLB_H`, `tlb_flush`, `pte_free_tlb`, `pmd_free_tlb`, `p4d_free_tlb`, `pud_free_tlb`.
- Callable helpers or declarations: `tlb_flush`.
- Direct dependencies pulled into the interface: `<asm/tlbflush.h>`, `<asm-generic/tlb.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<asm/tlbflush.h>`, `<asm-generic/tlb.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

It integrates with the memory-management and early-boot layers, shaping how generic MM and linker code specialize their behavior for s390.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 144 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
