# Research: sources/linux/arch/riscv/boot/dts/tenstorrent/Makefile

## Purpose
This file lists the Tenstorrent DTB emitted by the RISC-V boot DTS build.

## Important APIs/data structures
It contributes a single conditional target, `blackhole-card.dtb`, behind `CONFIG_ARCH_TENSTORRENT`.

## Control flow
Kbuild includes the DTB only when the Tenstorrent platform symbol is enabled.

## Dependencies
It depends on `CONFIG_ARCH_TENSTORRENT` and the matching DTS source.

## Integration points
It is the DTB bridge for the Tenstorrent platform menu entry in `Kconfig.socs`.

## Risks
The file is simple; the main risk is a stale path or board rename.

## Test/build signals
The signal is successful build output of `blackhole-card.dtb` for Tenstorrent-enabled configurations.
