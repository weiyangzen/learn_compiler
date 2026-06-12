# Research: sources/linux/arch/powerpc/platforms/8xx/micropatch.c

## Purpose
`sources/linux/arch/powerpc/platforms/8xx/micropatch.c` packages Motorola/Freescale CPM microcode patches for several optional 8xx feature combinations. It selects the appropriate patch payload and register programming values at build time, then exposes a single loader that `cpm_reset()` can call during very early CPM initialization.

## Important APIs/Data Structures
Key entry points are `cpm_write_patch`, `cpm_load_patch`. Important local data structures include `patch_params`, `spi_pram`. Direct header coupling is visible through includes such as `linux/init.h`, `linux/errno.h`, `linux/sched.h`, `linux/kernel.h`, `linux/param.h`, `linux/string.h`, `linux/mm.h`, `linux/interrupt.h`, ....

## Control Flow
There is almost no branching at runtime beyond build-time feature selection. Preprocessor gates choose one patch payload set, `cpm_write_patch()` copies the selected words into CPM memory, and `cpm_load_patch()` writes the accompanying parameter registers during CPM initialization.

## Dependencies
Compile-time dependencies include `linux/init.h`, `linux/errno.h`, `linux/sched.h`, `linux/kernel.h`, `linux/param.h`, `linux/string.h`, `linux/mm.h`, `linux/interrupt.h`, `asm/irq.h`, `asm/page.h`, .... Visible config gates include `CONFIG_I2C_SPI_SMC1_UCODE_PATCH`, `CONFIG_I2C_SPI_UCODE_PATCH`, `CONFIG_PPC_EARLY_DEBUG_CPM`, `CONFIG_SMC_UCODE_PATCH`, `CONFIG_USB_SOF_UCODE_PATCH`.

## Integration Points
Integration is visible through init hooks  and exported interfaces .

## Risks
The patch payloads are opaque instruction/data blobs, so reviewability is poor and accidental corruption would be catastrophic. Config mismatches between the selected patch and the actual CPM feature layout could also break serial, I2C, USB, or SCC behavior very early.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_I2C_SPI_SMC1_UCODE_PATCH`, `CONFIG_I2C_SPI_UCODE_PATCH`, `CONFIG_PPC_EARLY_DEBUG_CPM`, `CONFIG_SMC_UCODE_PATCH`, `CONFIG_USB_SOF_UCODE_PATCH`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
