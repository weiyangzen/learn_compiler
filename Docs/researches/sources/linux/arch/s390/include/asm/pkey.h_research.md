# Research: sources/linux/arch/s390/include/asm/pkey.h

## Purpose
Declares the in-kernel API for converting s390 key blobs into protected keys via the pkey subsystem.

## Important APIs/data structures
The core API is `pkey_key2protkey()`. Execution flags `PKEY_XFLAG_NOMEMALLOC` and `PKEY_XFLAG_NOCLEARKEY` refine allocation behavior and whether clear-key tokens are accepted as input.

## Control flow
No inline logic exists. Callers provide a source key blob plus output buffers and optional flags, and the pkey subsystem returns the derived protected key material and metadata.

## Dependencies
Depends on generic ioctl/type support and the UAPI pkey definitions.

## Integration points
Used by in-kernel crypto consumers or device drivers that need protected-key derivation without going through a userspace API.

## Risks
The API touches cryptographic key material and explicitly allows callers to forbid memory allocation or clear-key acceptance. Misunderstanding the flags could produce unwanted sleeping behavior or weaker key-handling properties than intended.

## Test/build signals
Signals come from successful protected-key derivation across supported key types and correct failure behavior under restricted flags such as `PKEY_XFLAG_NOMEMALLOC`.
