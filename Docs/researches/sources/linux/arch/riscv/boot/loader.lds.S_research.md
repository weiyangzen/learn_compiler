# Research: sources/linux/arch/riscv/boot/loader.lds.S

## Purpose
This linker script places the `loader.S` payload at the kernel link address and defines the section layout for the `loader` artifact.

## Important APIs/data structures
It sets `OUTPUT_ARCH(riscv)`, `ENTRY(_start)`, initializes the location counter to `KERNEL_LINK_ADDR`, and defines a single `.payload` section that includes all `.payload` input sections before aligning to 8 bytes.

## Control flow
Linker control flow is linear: position at the link address, emit payload contents, align, and finish.

## Dependencies
It depends on `asm/page.h` and `asm/pgtable.h` for `KERNEL_LINK_ADDR` and on the loader object exporting `_start` and a `.payload` section.

## Integration points
The boot Makefile uses this script when linking the `loader` intermediary that later becomes `loader.bin`.

## Risks
A wrong link address or section layout will produce a boot artifact that loads the payload at the wrong location. Since the script is intentionally tiny, there is no safety net for misplaced sections.

## Test/build signals
Signals include successful linking of `loader`, correct objcopy to `loader.bin`, and actual boot success on platforms that expect the loader format.
