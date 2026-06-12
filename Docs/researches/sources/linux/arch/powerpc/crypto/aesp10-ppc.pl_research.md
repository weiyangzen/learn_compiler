# Research: sources/linux/arch/powerpc/crypto/aesp10-ppc.pl

## Purpose
Perl code generator that emits Power10 AES assembly tuned for PowerPC calling and ABI variants. It belongs to the architecture-specific PowerPC crypto stack, where low-level code is selected only on matching CPUs and then registered into the kernel Crypto API.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `gen_block`.

## Control Flow
The generator runs through `gen_block`, derives instruction sequences and calling-convention details from the requested target flavour, and prints assembly source that later becomes part of the compiled crypto object.

## Dependencies
Crypto-side dependencies include the Linux Crypto API, CPU feature enablement, and any required SIMD context-management helpers.

## Integration Points
The emitted assembly is consumed by the sibling Makefile rule, assembled into an object, and then called by the C glue that registers the accelerated algorithm with the Crypto API.

## Risks
The main risk is correctness under low-level CPU-specific acceleration: wrong key scheduling, counter handling, SIMD state management, or fallback selection can produce silent data corruption or security regressions rather than obvious crashes.

## Test/Build Signals
The strongest build signal is whether the generated intermediate or final image is produced without tool errors and with the expected embedded sections or assembly output. Runtime confidence comes from algorithm registration, self-tests in the Crypto API stack, and successful encrypted/decrypted data paths on matching PowerPC hardware or emulation.
