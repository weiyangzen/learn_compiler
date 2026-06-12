# Research: sources/linux/arch/mips/include/asm/shmparam.h

## Purpose
This header defines the MIPS shared-memory attach alignment requirement used by System V shared memory code.

## Important APIs/Data Structures
It defines `__ARCH_FORCE_SHMLBA` and `SHMLBA`, with `SHMLBA` fixed at `0x40000`.

## Control Flow
There is no runtime control flow. The value is consumed by generic shared-memory code when validating or choosing attach addresses.

## Dependencies
The header is self-contained and has no includes.

## Integration Points
Generic IPC/shared-memory code uses `SHMLBA` to enforce architecture-specific attach alignment, and `__ARCH_FORCE_SHMLBA` signals that the architecture wants that rule applied strictly.

## Risks
The risk is architectural mismatch: if the alignment requirement stops matching what the MIPS memory/cache model expects, user mappings could become suboptimal or incorrect. Within this file, however, the contract is simple and explicit.

## Test/Build Signals
Build signals are trivial because the file only exports macros. Runtime signals would appear in SysV SHM attach behavior, especially whether requested addresses are aligned to the mandated boundary.
