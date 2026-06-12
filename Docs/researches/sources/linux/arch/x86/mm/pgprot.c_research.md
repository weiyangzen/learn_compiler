# Research: sources/linux/arch/x86/mm/pgprot.c

## Purpose
This file provides the x86 translation from generic VMA permission flags to architecture-specific PTE protection bits. It also layers in memory-encryption and protection-key state.

## Important APIs/data structures
- `protection_map[16]` maps the low four `VM_*` permission/shared bits to base page protections.
- `add_encrypt_protection_map()` post-processes the map so every entry becomes encrypted.
- `vm_get_page_prot()` is the exported API used to derive `pgprot_t` from `vm_flags_t`.

## Control flow
- `vm_get_page_prot()` indexes `protection_map` using the read/write/exec/shared bits.
- If Intel protection keys are enabled, it extracts pkey bits from `vm_flags` and adds the matching `_PAGE_PKEY_BIT*` bits.
- It then applies SME/SEV encryption policy through `__sme_set()` and masks unsupported bits with `__supported_pte_mask` when the mapping is present.

## Dependencies
- Depends on x86 paging definitions from `<asm/pgtable.h>`.
- Uses memory-encryption helpers from `<asm/mem_encrypt.h>`.
- Consumes `VM_PKEY_BIT*` definitions when `CONFIG_X86_INTEL_MEMORY_PROTECTION_KEYS` is enabled.

## Integration points
- Memory-management code calls `vm_get_page_prot()` when building VMA-backed page tables.
- `pkeys.c` influences the meaning of pkey-related `vm_flags` that this file converts into PTE bits.

## Risks
- The `protection_map` is compact but easy to mis-index if generic VM flags change.
- Encryption and pkey bits are added after the base lookup, so ordering bugs could silently change effective permissions.

## Test/build signals
- `vm_get_page_prot()` is exported, so link-time users provide broad build coverage.
- Runtime issues generally appear as incorrect VMA permissions rather than local diagnostics.
