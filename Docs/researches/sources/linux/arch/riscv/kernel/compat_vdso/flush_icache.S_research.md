# Research: sources/linux/arch/riscv/kernel/compat_vdso/flush_icache.S

## Purpose
Provides the compat VDSO `flush_icache` entry by reusing the generic RISC-V VDSO implementation.

## Important APIs/Data Structures
- The file is a thin include wrapper around `../vdso/flush_icache.S`.

## Control Flow
All runtime behavior lives in the included generic assembly. This wrapper only places that implementation into the compat VDSO build.

## Dependencies
Depends on the generic VDSO flush-icache implementation and the compat VDSO build rules.

## Integration Points
Supplies one of the exported compat VDSO symbols listed in `compat_vdso/Makefile`.

## Risks
- Any generic implementation assumptions about ABI width must remain valid for the compat build mode.

## Test/Build Signals
- The local Makefile assembles this file into the compat VDSO object list and later exports its symbol offset.
