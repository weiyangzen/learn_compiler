# Research: sources/linux/arch/riscv/lib/memset.S

## Purpose
Provides an optimized assembly `memset` for RISC-V using byte fill for short/misaligned prefixes and a Duff’s-device-style bulk machine-word fill for the main body.

## Important APIs/data structures
- `__memset` with weak/PI aliases.
- Broadcast logic that expands the byte fill value to the full register width.

## Control flow
- Small fills use byte stores only.
- Otherwise the destination is aligned to `SZREG`, the byte value is broadcast across the whole register, and a 32-store unrolled loop fills the aligned body.
- Remaining tail bytes are written one at a time.

## Dependencies
- Pure assembly plus `SZREG` and alias macros.

## Integration points
- Default architecture memset used across the kernel and as a fallback from other optimized helpers like `clear_page`.

## Risks
- The jump-into-loop-body Duff’s-device logic assumes fixed instruction sizing and correct offset math.
- Incorrect alignment handling would break both performance and memory safety.

## Test/build signals
- Build signal is unconditional inclusion.
- Runtime signal is correct fill behavior for small, large, aligned, and unaligned buffers.
