# Research: sources/linux/include/linux/mem_encrypt.h

## Purpose
Provides architecture-independent wrappers for memory encryption address-bit handling, especially AMD SME/SEV-style encrypted DMA and page-table address masks.

## Important APIs/Data Structures
- `__sme_set()` and `__sme_clr()` add or remove the SME encryption mask when `CONFIG_AMD_MEM_ENCRYPT` is enabled.
- `dma_addr_encrypted()`, `dma_addr_unencrypted()`, and `dma_addr_canonical()` convert DMA addresses between encrypted, unencrypted, and canonical forms.
- If architecture or AMD memory encryption support is absent, helpers become identity macros.

## Control Flow
Architecture headers may define encryption behavior; generic code calls these macros when preparing DMA or page-table values. The compile-time config selects real mask manipulation or no-op identity conversion.

## Dependencies
May include `asm/mem_encrypt.h` under `CONFIG_ARCH_HAS_MEM_ENCRYPT`. Uses global architecture state such as `sme_me_mask` when AMD memory encryption is enabled.

## Integration Points
Integrates generic DMA, memory-management, and architecture code with platform memory-encryption support without forcing every caller to include arch-specific headers.

## Risks
Using canonical versus encrypted address forms incorrectly can break DMA or page-table interpretation. No-op stubs mean code must still be correct on unencrypted builds. Assembly code is excluded by the `__ASSEMBLY__` guard.

## Test/Build Signals
Build signals include encrypted and unencrypted architecture configs. Runtime validation should cover DMA to encrypted/unencrypted buffers, page-table entry mask handling, and identity behavior when memory encryption is disabled.
