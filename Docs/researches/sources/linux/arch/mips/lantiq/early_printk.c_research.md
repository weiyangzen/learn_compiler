# Research: sources/linux/arch/mips/lantiq/early_printk.c

## Purpose
- Implements the early `prom_putchar()` hook for Lantiq SoCs by polling the ASC transmit FIFO directly before the regular serial driver is available.

## Important APIs/Data Structures
- `prom_putchar(char c)` is the sole entry point.
- Register macros `LTQ_ASC_FSTAT`, `LTQ_ASC_TBUF`, `TXMASK`, and `TXOFFSET` encode the early-console FIFO status and transmit buffer layout.

## Control Flow
- `prom_putchar()` disables local IRQs, spins until the transmit FIFO is ready, inserts `\r` before `\n`, writes the byte with `ltq_w8()`, and restores IRQ state.
- Endianness changes the transmit-buffer byte offset, so the macro setup selects a different `LTQ_ASC_TBUF` expression on big-endian kernels.

## Dependencies
- Depends on `LTQ_EARLY_ASC` and `ltq_r32`/`ltq_w8` definitions from `lantiq_soc.h` plus `local_irq_save()` from the generic kernel headers.
- Only participates in the build when `CONFIG_EARLY_PRINTK` is enabled by the Lantiq Makefile.

## Integration Points
- Supplies the very first console output path during platform bring-up and panic debugging.
- It is typically used before normal device-tree-driven serial probing or clock framework setup has finished.

## Risks
- This is hard-wired MMIO polling with interrupts disabled, so an incorrect base address or FIFO interpretation can hang the boot path while trying to print diagnostics.

## Test/Build Signals
- The signal is straightforward: early boot messages either appear on the expected UART or they do not.
- No self-tests exist; reliability is inferred from early console output during boot and crash scenarios.
