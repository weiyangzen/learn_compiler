# Research: sources/linux/include/linux/purgatory.h

## Purpose
Declares shared kexec purgatory SHA verification symbols and region descriptors.

## Important APIs/Data Structures
`struct kexec_sha_region` stores a start address and length. Extern symbols are `purgatory_sha_regions[KEXEC_SEGMENT_MAX]` and `purgatory_sha256_digest[SHA256_DIGEST_SIZE]`.

## Control Flow
Kexec code populates SHA regions and expected digest, and purgatory code references the global symbols during verification before jumping to the new kernel.

## Dependencies
Includes types, SHA-256 constants, and kexec UAPI definitions.

## Integration Points
Kexec image loading, architecture purgatory code, and sparse checking rely on these declarations.

## Risks
The symbols must remain global for kexec symbol lookup. Region ordering, lengths, and digest contents are security-critical for image verification.

## Test/Build Signals
Kexec builds with purgatory sparse checks and boot-into-kexec tests validate integration.
