# Research: sources/linux/arch/microblaze/lib/divsi3.S

## Purpose
Implements signed 32-bit division in assembly for MicroBlaze.

## Important APIs/Data Structures
Defines the `__divsi3` function with software long-division over registers `r5` and `r6`, returning the quotient in `r3`.

## Control Flow
The routine handles zero/divide-by-zero and sign normalization first, then performs a shift/subtract division loop over 32 iterations, tracks remainder in temporary registers, and negates the quotient at the end when the dividend/divisor signs differ.

## Dependencies
Depends only on the MicroBlaze calling convention and assembler/linkage macros.

## Integration Points
Used by compiler-generated signed division operations and exported through `microblaze_ksyms.c`.

## Risks
Division-by-zero returns zero rather than trapping, which is a specific helper policy and not a hardware exception. Arithmetic correctness depends on careful sign handling.

## Test/Build Signals
Build signal is the presence of `__divsi3` in the architecture lib object list.
