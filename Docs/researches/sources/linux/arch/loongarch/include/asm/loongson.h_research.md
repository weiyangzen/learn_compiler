# Research: sources/linux/arch/loongarch/include/asm/loongson.h

## Purpose
Defines the LoongArch-side contract for Loongson platform register map. The file comment highlights author: huacai chen <chenhuacai@loongson.cn> copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: LOONGSON_REG, LOONGSON_LIO_BASE, LOONGSON_LIO_SIZE, LOONGSON_LIO_TOP, LOONGSON_BOOT_BASE, LOONGSON_BOOT_SIZE, LOONGSON_BOOT_TOP, LOONGSON_REG_BASE, LOONGSON_REG_SIZE, LOONGSON_REG_TOP
- typedefs/aliases: AcpiEventStatusBits
- functions/hooks: xconf_writel, xconf_writeq, enable_gpe_wakeup, enable_pci_wakeup

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as xconf_writel, xconf_writeq, enable_gpe_wakeup, enable_pci_wakeup. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/init.h>, <linux/io.h>, <linux/irq.h>, <linux/pci.h>, <asm/addrspace.h>, <asm/bootinfo.h>

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
These interfaces describe platform or firmware contracts. If the data layout drifts from what boot firmware or platform code expects, failures usually appear very early and are difficult to recover from.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
