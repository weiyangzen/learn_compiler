# Research: sources/linux/tools/arch/riscv/include/uapi/asm/bitsperlong.h

## Purpose
This UAPI header defines RISC-V userspace `long` width from the compiler pointer size and imports generic derived definitions.

## Important APIs/Data Structures
- Defines `__BITS_PER_LONG (__SIZEOF_POINTER__ * 8)`.
- Includes `<asm-generic/bitsperlong.h>`.

## Control Flow
There is no runtime flow. Width is computed during preprocessing from compiler-provided `__SIZEOF_POINTER__`.

## Dependencies
It depends on `__SIZEOF_POINTER__` and generic bits-per-long definitions.

## Integration Points
RISC-V 32-bit and 64-bit UAPI builds use this header for ABI-sensitive layout constants.

## Risks
Cross-preprocessing with a host compiler instead of the target compiler can produce the wrong width. This affects structure layout and syscall decoding.

## Test/Build Signals
Successful rv32 and rv64 preprocessing with expected `__BITS_PER_LONG` values is the key signal.
