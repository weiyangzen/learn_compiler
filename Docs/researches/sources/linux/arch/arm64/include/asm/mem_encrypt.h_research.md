# Research: sources/linux/arch/arm64/include/asm/mem_encrypt.h

## Purpose
Defines the arm64 memory-encryption abstraction used for confidential-computing guests, especially Arm CCA Realm integration and DMA address conversion rules for protected versus shared buffers.

## Important APIs/Data Structures
Key interfaces are `struct arm64_mem_crypt_ops`, `arm64_mem_crypt_ops_register()`, `set_memory_encrypted()`, `set_memory_decrypted()`, `realm_register_memory_enc_ops()`, `force_dma_unencrypted()`, `dma_addr_unencrypted()`, and `dma_addr_canonical()`.

## Control Flow
The file mostly declares a registration-based interface: a backend supplies encrypt/decrypt page operations, and higher layers call generic `set_memory_*` helpers. The inline DMA helpers then decide whether the device path must force unencrypted buffers and how to toggle the Realm-specific non-secure shared IPA bit when passing DMA addresses out and back.

## Dependencies
Depends on `asm/rsi.h` for Realm world detection and shared-address bits, and on a backend implementation that registers actual encryption operations.

## Integration Points
Integrated by confidential-computing support, page attribute management, and DMA mapping code that must hand shared buffers to devices while keeping ordinary guest memory protected.

## Risks
The semantics are security-sensitive: using the wrong address form for DMA can expose protected memory or make devices access an unreachable IPA. Backend registration also has to be unique and early enough for callers to rely on it.

## Test/Build Signals
Signals are successful confidential-guest boot, working DMA for shared buffers, and correct transition of pages between encrypted and decrypted states without data loss.
