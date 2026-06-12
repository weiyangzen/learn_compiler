# Research: sources/linux/arch/x86/purgatory/purgatory.c

## Purpose
This file provides the tiny C core of purgatory: it verifies SHA-256 hashes over selected memory regions before allowing control to pass from one kernel to the next.

## Important APIs/Data Structures
- `purgatory_sha256_digest` stores the expected digest.
- `purgatory_sha_regions` lists the regions to hash.
- `verify_sha256_digest()` computes a SHA-256 over all configured regions.
- `purgatory()` is the entry point called from assembly.

## Control Flow
- `purgatory()` calls `verify_sha256_digest()`.
- If the digest mismatches, the code loops forever rather than jumping into the new kernel.
- A dummy `warn()` implementation exists only to satisfy reused string/memory helper code.

## Dependencies
- Depends on the freestanding SHA-256 implementation and compressed-boot string/error helpers.

## Integration Points
- Called from `setup-x86_64.S` before `entry64` transfers control to the next kernel.

## Risks
- Failure behavior is intentionally a hard stop; there is no logging path in normal operation.
- Integrity guarantees depend on the calling code correctly populating the digest and region list.

## Test/Build Signals
- Built into the purgatory binary.
- Correct operation is generally inferred from successful or intentionally blocked kexec transitions.
