# Research: sources/linux/arch/s390/purgatory/purgatory.c

## Purpose
Implements the SHA-256 integrity check that purgatory uses to verify the next kernel image before
handing control to it.

## Important APIs/Data Structures
Important APIs and data are `verify_sha256_digest()`, `struct kexec_sha_region`,
`purgatory_sha_regions`, and `purgatory_sha256_digest`. The file also uses the freestanding SHA-256
context and update/final functions.

## Control Flow
The routine initializes a SHA-256 context, iterates across every region in the fixed-size
`purgatory_sha_regions` array, hashes the memory ranges in order, finalizes the digest, and returns
non-zero when the computed digest does not match the expected one. There is no branching beyond the
linear hash pass and final compare.

## Dependencies
Depends on `linux/kexec.h`, `crypto/sha2.h`, `linux/string.h`, and the purgatory symbol declarations
from `asm/purgatory.h`. In the build, it is linked into the freestanding purgatory binary rather
than the ordinary kernel runtime.

## Integration Points
Integration is direct with `head.S`, which calls `verify_sha256_digest()` before any irreversible
jump or crash-memory swap. The data arrays it reads are populated by the kexec image-building path
outside this file.

## Risks
The main risk is that the function hashes all fixed slots, so correctness relies on unused region
descriptors being zeroed consistently by the image builder. Any mismatch in region ordering or
populated digest data would prevent successful handoff.

## Test/Build Signals
Build signals are the freestanding purgatory compilation flags and the fact that this function is
the only C-level logic in the runtime handoff image. Runtime validation happens during kexec
verification, not via standalone tests.
