# Research: sources/linux/arch/powerpc/include/asm/mem_encrypt.h

## Purpose
Declares PowerPC secure-memory encryption helpers used by secure-guest support. It also defines the DMA policy hook that forces unencrypted DMA mappings when the kernel itself is running as a secure guest.

## Important APIs/Data Structures
Important APIs are `force_dma_unencrypted(struct device *dev)`, `set_memory_encrypted()`, and `set_memory_decrypted()`. `force_dma_unencrypted()` is a simple inline wrapper around `is_secure_guest()`.

## Control Flow
Runtime flow is straightforward: DMA users may query whether mappings must remain unencrypted, and secure-memory management code can request page-range encryption state changes through the declared helpers.

## Dependencies
Dependencies include `asm/svm.h` for `is_secure_guest()`, Linux integer types, and device declarations. The actual memory-encryption implementation lives elsewhere.

## Integration Points
Integration points include DMA mapping policy and secure guest memory setup/teardown paths, especially those coordinating with ultravisor or secure-VM support.

## Risks
Risk is mostly policy coupling. Returning `is_secure_guest()` directly from `force_dma_unencrypted()` means callers inherit all assumptions about secure-guest DMA behavior; if the underlying secure-guest model changes, this header may need to become more nuanced.

## Test/Build Signals
Build signals are compile coverage with secure-memory support enabled. Runtime validation should cover secure guest DMA, plus encryption/decryption transitions on pages that must move between normal and protected contexts.
