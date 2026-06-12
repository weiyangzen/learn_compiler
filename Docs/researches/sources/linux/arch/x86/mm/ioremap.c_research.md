# Research: sources/linux/arch/x86/mm/ioremap.c

## Purpose
Implements x86 physical-to-virtual remapping for MMIO and selected RAM remap cases. The file enforces resource and cache-attribute policy, supports encrypted/decrypted mappings for confidential-computing guests, wires in mmiotrace hooks, and provides the early fixmap-backed ioremap bootstrap.

## Important APIs/data structures
- Core mapper: `__ioremap_caller()`.
- Public map/unmap APIs: `ioremap()`, `ioremap_uc()`, `ioremap_wc()`, `ioremap_wt()`, `ioremap_cache()`, `ioremap_encrypted()`, `ioremap_prot()`, `iounmap()`.
- Resource policy helpers: `__ioremap_check_ram()`, `__ioremap_check_encrypted()`, `__ioremap_check_other()`, `__ioremap_check_mem()`.
- RAM remap/encryption policy: `arch_memremap_wb()`, `arch_memremap_can_ram_remap()`, `early_memremap_pgprot_adjust()`, `phys_mem_access_encrypted()`, `early_memremap_{encrypted,decrypted}{,_wp}()`.
- Early boot fixmap state: `bm_pte[]`, `early_ioremap_init()`, `__early_set_fixmap()`.
- Data structure: `struct ioremap_desc { unsigned int flags; }`.

## Control flow
`__ioremap_caller()` validates size and physical address, walks the iomem resource tree to detect RAM or forced-encryption ranges, rejects remaps of ordinary system RAM, page-aligns the request, strips non-address bits, reserves a memtype, derives the final encrypted/decrypted and cache-mode `pgprot_t`, allocates a `vm_struct`, optionally synchronizes direct-map cache attributes, and installs page tables via `ioremap_page_range()`. On success it records the mapping in mmiotrace and warns if the request spans multiple BARs.

`iounmap()` checks that the address came from ioremap space, issues mmiotrace unmap notifications, finds the owning `vm_struct`, tells KMSAN about the unmap, frees the memtype reservation, removes the vm area, and drops the descriptor.

The confidential-computing branch decides when RAM should be mapped decrypted, especially for persistent memory, EFI/setup data, and reserved E820 regions. Early boot uses a single fixmap PMD plus `bm_pte[]` to provide temporary mappings before the full vmalloc/ioremap infrastructure exists.

## Dependencies
- Generic VM and I/O layers: `vmalloc`, `vm_struct`, `ioremap_page_range()`, `memremap()`, iomem resource walking.
- PAT/memtype and page-attribute infrastructure.
- Confidential-computing support: SEV/TDX-related `cc_platform_*`, EFI metadata, boot params setup-data chain.
- Debug/instrumentation: mmiotrace and KMSAN.

## Integration points
- Central architecture backend for virtually all x86 `ioremap_*` and many `memremap` flows.
- Used during both early boot (`early_ioremap_init`, fixmaps) and normal runtime (vmalloc-based IO mappings).
- Feeds mmiotrace and KMSAN with lifecycle information.
- Shares encryption policy with `mem_encrypt.c` and `mem_encrypt_amd.c`.

## Risks
- Mapping system RAM through ioremap is explicitly rejected; relaxing that accidentally would be a correctness and security bug.
- Cache-attribute negotiation depends on memtype reservation and direct-map synchronization; mismatches can produce undefined MMIO behavior.
- The encrypted/decrypted decision tree is subtle for SEV/TDX/EFI/setup-data cases and can break boot if a range is mapped with the wrong attribute.
- `iounmap()` assumes the caller serializes duplicate unmaps; misuse will trip warnings or crash paths.

## Test/build signals
- Config sensitivity: EFI, AMD memory encryption, KMSAN, mmiotrace, 32/64-bit fixmap layout assumptions.
- Runtime signals include memtype reservation failures, warnings for RAM remaps or multi-BAR mappings, and successful early fixmap setup.
- Strong validation includes MMIO drivers using each cache mode, memremap of EFI/setup-data/persistent memory, and encrypted guest boots.
