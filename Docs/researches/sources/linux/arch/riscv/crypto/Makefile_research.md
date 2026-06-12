# Research: sources/linux/arch/riscv/crypto/Makefile

## Purpose
This Makefile binds the RISC-V crypto Kconfig options to their object-file bundles.

## Important APIs/data structures
It builds `aes-riscv64.o` from `aes-riscv64-glue.o`, `aes-riscv64-zvkned.o`, `aes-riscv64-zvkned-zvbb-zvkg.o`, and `aes-riscv64-zvkned-zvkb.o` when `CONFIG_CRYPTO_AES_RISCV64` is set. It builds `sm4-riscv64.o` from `sm4-riscv64-glue.o` and `sm4-riscv64-zvksed-zvkb.o` when `CONFIG_CRYPTO_SM4_RISCV64` is set.

## Control flow
Kbuild resolves the two `obj-*` selectors at build time and links the per-algorithm composite objects from their glue and assembly components.

## Dependencies
It depends directly on the two crypto Kconfig symbols and indirectly on all the source files named in the object lists.

## Integration points
This file is the handoff from configuration to compilation. The glue C files and vector assembly routines only become part of the architecture build through this Makefile.

## Risks
Composite object ordering matters when exported symbols and init code must link cleanly. If a source file is omitted here, the glue code may still compile but fail at link time due to missing assembly entry points.

## Test/build signals
Signals include successful module/object linkage and correct presence or absence of the AES and SM4 accelerated implementations in built kernels.
