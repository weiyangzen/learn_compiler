# Research: sources/linux/drivers/virt/coco/pkvm-guest/arm-pkvm-guest.c

## Purpose
Implements protected KVM guest hypervisor service hooks for Arm64 memory sharing/unsharing and optional MMIO guard registration.

## Important APIs/Data Structures
Important functions are `pkvm_init_hyp_services()`, `pkvm_set_memory_encrypted()`, `pkvm_set_memory_decrypted()`, `__set_memory_range()`, `arm_smccc_do_one_page()`, and `mmio_guard_ioremap_hook()`. It registers `struct arm64_mem_crypt_ops pkvm_crypt_ops` and stores the hypervisor granule in `pkvm_granule`.

## Control Flow
Initialization verifies required KVM SMCCC services, queries hypervisor memory granule size, registers memory encryption/decryption ops, and registers an ioremap protection hook if MMIO guard is available. Memory sharing walks pages, then walks hypervisor granules within each page, invoking the appropriate SMCCC function. The MMIO hook detects device mappings and issues guard hypercalls per page.

## Dependencies
Depends on Arm SMCCC, Arm64 hypervisor service discovery, Arm64 memory encryption ops, ioremap hooks, page table protection constants, and `virt_to_phys()`.

## Integration Points
Used by Arm64 protected guests so generic set-memory encrypted/decrypted callers can share memory with the hypervisor. The MMIO guard hook integrates with ioremap protection setup for device mappings.

## Risks
Initialization returns silently if any required hypervisor service is missing. `res.a0 > PAGE_SIZE` is treated as invalid because it includes error codes; unusual valid granules larger than a page would be ignored. MMIO guard failures only warn once and do not fail ioremap.

## Test/Build Signals
Build with `CONFIG_ARM_PKVM_GUEST`. Runtime signals include successful SMCCC service discovery, memory share/unshare success for multi-page ranges, and MMIO guard invocation for device mappings.
