# Research: sources/linux/arch/mips/sgi-ip32/ip32-dma.c

## Purpose
Provides the IP32-specific DMA-to-physical translation override. The implementation is organized around entry points like `phys_to_dma`, `dma_to_phys`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `phys_to_dma`, `dma_to_phys`. notable register or flag macros include `RAM_OFFSET_MASK`.

## Control Flow
The file is mostly platform glue: early hooks initialize local state and later callbacks are invoked by the generic kernel subsystems that own the surrounding workflow.

## Dependencies
Direct dependencies include `linux/dma-direct.h`, `asm/ip32/crime.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
The main risk is subtle platform drift: the file may still compile while its hooks no longer match surrounding hardware or generic subsystem expectations.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/dma-direct.h`, `asm/ip32/crime.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
