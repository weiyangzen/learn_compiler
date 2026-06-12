# Research: sources/linux/arch/x86/mm/mem_encrypt.c

## Purpose
Provides architecture-common memory-encryption policy glue for x86 confidential-computing modes. It answers whether DMA must use unencrypted/shared memory, prints active encryption features, and sizes SWIOTLB appropriately for encrypted guests.

## Important APIs/data structures
- `force_dma_unencrypted(struct device *dev)`: architecture override for DMA-direct allocation policy.
- `mem_encrypt_init()`: late-enough init hook that updates SWIOTLB attributes and prints feature state.
- `mem_encrypt_setup_arch()`: earlier arch setup that adjusts E820 tables for SNP and scales SWIOTLB size for encrypted guests.

## Control flow
`force_dma_unencrypted()` returns true unconditionally for guest-memory-encrypted environments such as SEV/TDX. For host SME it compares device DMA mask limits against the encryption-mask bit and requires unencrypted DMA when the device cannot address encrypted physical addresses.

`mem_encrypt_init()` exits quickly when memory encryption is absent; otherwise it updates SWIOTLB memory attributes, prepares secure-TSC handling for SNP, and prints a vendor/mode summary.

`mem_encrypt_setup_arch()` fixes up SNP E820 tables when needed, then for guest-encrypted platforms computes a SWIOTLB size at roughly 6% of RAM, clamps it, applies it, and installs virtio restricted-memory callbacks.

## Dependencies
- `cc_platform_has()` attributes and `cc_vendor`.
- SWIOTLB, DMA-direct, virtio restricted-memory hooks.
- AMD SEV/SNP status printing via `sev_show_status()` and `snp_fixup_e820_tables()`.

## Integration points
- Feeds DMA mapping policy before drivers allocate buffers.
- Influences early boot memory-map correctness in SNP environments.
- Coordinates with virtio and SWIOTLB to keep encrypted guests functional without driver changes.

## Risks
- Wrong DMA-unencrypted decisions will manifest as device failures or data corruption rather than obvious MM crashes.
- SWIOTLB sizing is heuristic; underestimation harms I/O-heavy guests while overestimation consumes scarce low memory.

## Test/build signals
- Runtime output includes the printed memory-encryption feature summary.
- Validation comes from DMA-capable devices and virtio working correctly in SME/SEV/TDX guests, plus SNP boot success after E820 fixups.
