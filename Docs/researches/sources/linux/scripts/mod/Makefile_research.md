# Research: sources/linux/scripts/mod/Makefile

## Purpose
This Makefile builds host tools and generated headers used by module post-processing.

## Important APIs/Data Structures
It declares `modpost` and `mk_elfconfig` as host programs, `empty.o` as an always-built target, and `modpost-objs` as `modpost.o file2alias.o sumversion.o symsearch.o`. Generated outputs include `elfconfig.h` and `devicetable-offsets.h`.

## Control Flow
Kbuild compiles `empty.o`, runs `mk_elfconfig` to describe the target ELF class/endian, assembles `devicetable-offsets.s`, then uses `filechk,offsets` to produce device table offsets.

## Dependencies
It depends on Kbuild host program rules, `empty.c`, `mk_elfconfig.c`, `devicetable-offsets.c`, and target compiler output.

## Integration Points
The generated headers feed `modpost`, `file2alias`, `sumversion`, and `symsearch` so host tools can parse target ELF and target device-id structures correctly.

## Risks
Missing explicit dependencies would let host objects build against stale generated headers; this file lists them manually to avoid that.

## Test/Build Signals
Successful host-tool build produces `scripts/mod/modpost`, `scripts/mod/mk_elfconfig`, `elfconfig.h`, and `devicetable-offsets.h`.
