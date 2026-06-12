# Research: sources/linux/arch/arm64/include/uapi/asm/mman.h

## Purpose
- Extends the generic mmap and mprotect ABI with ARM64-specific protection bits and pkey interpretation.

## Important APIs/data structures
- `PROT_BTI` and `PROT_MTE` expose branch-target identification and tagged-memory mapping attributes.
- `PKEY_DISABLE_EXECUTE`, `PKEY_DISABLE_READ`, and the overridden `PKEY_ACCESS_MASK` adapt protection-key semantics for ARM64.

## Control flow
- Compile-time only; user-space programs pass these bits through existing mmap or pkey syscalls and the kernel interprets them elsewhere.

## Dependencies
- Depends on `asm-generic/mman.h` plus ARM64 memory protection features.

## Integration points
- Part of the user-memory protection ABI used by runtimes, sanitizers, JITs, and security features.

## Risks
- These bits are public ABI. Reassignment or incompatible semantic changes would break userspace memory-management code.

## Test/build signals
- Validation comes from headers install, mmap or mprotect feature tests, and BTI or MTE runtime behavior.
