# Research: sources/linux/arch/loongarch/include/asm/pci.h

## Purpose
Defines the LoongArch-side contract for PCI resource baseline and MCFG hook. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: PCIBIOS_MIN_IO, PCIBIOS_MIN_MEM, PCIBIOS_MIN_CARDBUS_IO, HAVE_PCI_MMAP, pcibios_assign_all_busses
- functions/hooks: mcfg_addr_init

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <linux/ioport.h>, <linux/list.h>, <linux/types.h>, <asm/io.h>, <asm-generic/pci.h>
- externally provided symbols: mcfg_addr_init

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
