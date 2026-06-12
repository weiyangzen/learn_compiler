# Research: sources/linux/arch/powerpc/kernel/vdso/vgetrandom-chacha.S

## Purpose
This file provides the PowerPC assembly implementation of the ChaCha-based core used by the vDSO `getrandom()` fast path.

## Important APIs/Data Structures
- Defines vector/scalar assembly macros such as `QUARTERROUND4` and the supporting register choreography for ChaCha rounds.
- Implements the low-level block-generation routine used by the generic vDSO getrandom machinery.
- Operates on ChaCha state words and output buffers according to the common `vgetrandom` contract.

## Control Flow
The routine loads the ChaCha state, runs the required quarter-round and double-round transformations in assembly for PowerPC, mixes the transformed state with the original state, and stores the resulting keystream/output bytes back to the caller-visible buffer.

## Dependencies
- Coupled to the common vDSO getrandom C/ABI layer and symbol names expected by the getrandom build.
- Depends on PowerPC assembly macros and ABI conventions.

## Integration Points
- Used under the exported `__kernel_getrandom` path as the architecture-optimized random-block generator.
- Linked into both 32-bit and 64-bit vDSO images when getrandom support is built.

## Risks
- Cryptographic core code is highly correctness-sensitive; register or endianness mistakes silently corrupt output.
- Assembly optimization makes review harder than the surrounding wrappers, so regression testing matters.

## Test/Build Signals
- Build integration is visible through the vDSO Makefile object lists.
- Runtime validation is successful vDSO getrandom output and conformance with the shared common implementation behavior.
