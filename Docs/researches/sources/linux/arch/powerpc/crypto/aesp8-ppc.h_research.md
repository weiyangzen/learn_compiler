# Research: sources/linux/arch/powerpc/crypto/aesp8-ppc.h

## Purpose
Shared Power8 AES key schedule structures and assembly helper prototypes. It belongs to the architecture-specific PowerPC crypto stack, where low-level code is selected only on matching CPUs and then registered into the kernel Crypto API. As a header, it primarily defines compile-time contracts rather than standalone runtime behavior.

## Important APIs/Data Structures
The file is mostly declarative, so its important surface is the literal layout, directives, or generated text it contributes rather than a large named API set. The include list shows direct coupling to `linux/types.h`, `crypto/aes.h`.

## Control Flow
There is no independent runtime path here; consumers include the header and then use its declarations, inline helpers, constants, or structure layouts to drive early boot or crypto code elsewhere.

## Dependencies
Direct source dependencies include `linux/types.h`, `crypto/aes.h`. Crypto-side dependencies include the Linux Crypto API, CPU feature enablement, and any required SIMD context-management helpers.

## Integration Points
Assembler and C glue share this header so key schedules, vector layouts, and helper prototypes stay ABI-compatible across the Power8/Power10 implementations.

## Risks
The main risk is correctness under low-level CPU-specific acceleration: wrong key scheduling, counter handling, SIMD state management, or fallback selection can produce silent data corruption or security regressions rather than obvious crashes. Even though the file may be declarative, a mismatch in constants, section layout, or build gating can break consumers far away from the declaration point.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC crypto objects is the first signal that the local contracts are consistent. Runtime confidence comes from algorithm registration, self-tests in the Crypto API stack, and successful encrypted/decrypted data paths on matching PowerPC hardware or emulation.
