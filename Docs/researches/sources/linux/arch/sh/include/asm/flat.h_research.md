# Research: sources/linux/arch/sh/include/asm/flat.h

## Purpose
Publishes SH-specific FLAT/FDPIC relocation helpers for no-MMU loaders and binary format support.

## Important APIs/Data Structures
- Primary callable routines include `flat_get_addr_from_rp`, `flat_put_addr_at_rp`.
- Important macros and constants include `__ASM_SH_FLAT_H`, `FLAT_PLAT_INIT(_r)`.
- Direct include dependencies visible in the file are `<linux/unaligned.h>`.

## Control Flow
- The file's executable flow is concentrated in `flat_get_addr_from_rp`, `flat_put_addr_at_rp`, which are the main entry points other SH code reaches.
- The file mainly shapes runtime behavior indirectly by defining the register layouts, relocation values, or ABI constants that loaders, ptrace, and dump code obey.

## Dependencies
- Direct include dependencies are `<linux/unaligned.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- User ABI consumers such as loaders, ptrace, signal delivery, core dumps, or debuggers rely on this contract staying stable.

## Risks
- ABI drift here can break loaders, core dumps, ptrace tools, or FDPIC/vDSO assumptions for existing binaries.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `flat_get_addr_from_rp`, `flat_put_addr_at_rp`.
- ABI-facing confidence comes from successful exec, signal delivery, core dumps, ptrace, or module loading on SH binaries that exercise the contract.
- File shape signal: this header is 33 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
