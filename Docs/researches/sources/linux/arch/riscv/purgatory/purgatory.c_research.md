# Research: sources/linux/arch/riscv/purgatory/purgatory.c

## Purpose
This file is the C portion of the RISC-V purgatory runtime. Its job is to verify that the kexec-loaded image segments still match the expected SHA-256 digest before control is handed to the replacement kernel.

## Important APIs/Data Structures
The two important data objects are `purgatory_sha256_digest` and `purgatory_sha_regions`, both placed in `.kexec-purgatory`. The main functions are `verify_sha256_digest()` and `purgatory()`.

## Control Flow
`verify_sha256_digest()` initializes a SHA-256 context, iterates over `purgatory_sha_regions`, hashes each segment range, finalizes the digest, and compares it against the embedded expected digest. `purgatory()` calls that helper and, on mismatch, loops forever instead of entering the new kernel. On success it returns to the assembly stub in `entry.S`, which then jumps to the replacement kernel.

## Dependencies
The file depends on generic purgatory support structures, SHA-256 routines, and simple string/memory helpers. It also depends on external setup code filling the region table and expected digest before execution.

## Integration Points
This is the integrity gate in the RISC-V kexec path. It sits between the assembly entry stub and the final jump to the new kernel.

## Risks
A digest mismatch intentionally bricks the transition by spinning forever, which is the safe behavior but can be hard to diagnose without surrounding kexec logs. Correctness also depends on the region table reflecting exactly the segments that need protection.

## Test/Build Signals
The embedded `.kexec-purgatory` symbols are the build-time integration points. Runtime validation is whether a known-good kexec transition proceeds and a tampered image is refused.
