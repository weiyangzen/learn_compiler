# Research: sources/linux/arch/powerpc/crypto/aes-gcm-p10.S

## Purpose
Power10 assembly implementation of stitched AES-GCM primitives. It belongs to the architecture-specific PowerPC crypto stack, where low-level code is selected only on matching CPUs and then registered into the kernel Crypto API.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `__More_1x`, `__Loop_1x`, `__Loop_aes_1state`, `__Encrypt_1x`, `__Loop_aes_pstate`, `__Write_partial`, `__Encrypt_partial`, `__Inp_msg_less16`. The include list shows direct coupling to `asm/ppc_asm.h`, `linux/linkage.h`.

## Control Flow
Execution is encoded directly in assembly labels such as `__More_1x`, `__Loop_1x`, `__Loop_aes_1state`, `__Encrypt_1x`, `__Loop_aes_pstate`, `__Write_partial`. Control passes through those labels with no C runtime available yet, so register setup, firmware calls, cache handling, or arithmetic happens exactly in the order written.

## Dependencies
Direct source dependencies include `asm/ppc_asm.h`, `linux/linkage.h`. Crypto-side dependencies include the Linux Crypto API, CPU feature enablement, and any required SIMD context-management helpers.

## Integration Points
At runtime this code integrates through the Linux Crypto API algorithm descriptors and, where applicable, through assembly helpers that execute on Power-specific SIMD or crypto instructions.

## Risks
The main risk is correctness under low-level CPU-specific acceleration: wrong key scheduling, counter handling, SIMD state management, or fallback selection can produce silent data corruption or security regressions rather than obvious crashes.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC crypto objects is the first signal that the local contracts are consistent. Runtime confidence comes from algorithm registration, self-tests in the Crypto API stack, and successful encrypted/decrypted data paths on matching PowerPC hardware or emulation.
