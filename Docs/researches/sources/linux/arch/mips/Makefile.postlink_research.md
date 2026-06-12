# Research: sources/linux/arch/mips/Makefile.postlink

## Purpose
This file defines the MIPS-specific post-link pass for `vmlinux`. It exists to run architecture validation and binary-rewrite steps after the normal link is done.

## Important APIs/Data Structures
The important commands are `CMD_LS3_LLSC` for `arch/mips/tools/loongson3-llsc-check` and `CMD_RELOCS` for `arch/mips/boot/tools/relocs`.
The relevant targets are `vmlinux` and `vmlinux.unstripped`.

## Control Flow
The file includes `auto.conf` and `scripts/Kbuild.include`, then redefines the `vmlinux` targets to run post-link actions conditionally. If `CONFIG_CPU_LOONGSON3_WORKAROUNDS=y`, it runs the LL/SC checker. If `CONFIG_RELOCATABLE=y`, it runs the relocation inserter. The commands are guarded so a no-op build still succeeds cleanly.

## Dependencies
It depends on the helper binaries built from `arch/mips/tools` and `arch/mips/boot/tools`, plus the configuration symbols that enable each pass.

## Integration Points
This makefile sits after the main link but before the final architecture image is considered complete. It is the handoff point between the general MIPS build and architecture-specific binary fixup/validation logic.

## Risks
Because it mutates or validates the linked image after the fact, failures here can be confusing if someone only inspects compile logs. The file is also easy to overlook when modifying relocatable-kernel support or Loongson workaround behavior.

## Test/Build Signals
Expected log markers are the `LLSCCHK` and `RELOCS` command labels. Those steps only appear when the matching Kconfig symbols are enabled, so their presence or absence is a useful configuration signal.
