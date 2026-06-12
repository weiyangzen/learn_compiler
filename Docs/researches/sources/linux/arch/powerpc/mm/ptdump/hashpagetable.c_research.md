# Research: sources/linux/arch/powerpc/mm/ptdump/hashpagetable.c

## Purpose
- Traverses kernel virtual memory and the Linux page tables to locate and print live hash page table entries (HPTEs) on hash-MMU Book3S64 systems.
- Exposes information unavailable from the Linux page tables alone, such as primary versus secondary HPTE placement, actual page size encodings, and bolted hash entries.

## Important APIs/Data Structures
- `native_find()` and `pseries_find()` search the native HPT or firmware-mediated HPT interface for a matching HPTE.
- `decode_r()` and `hpte_find()` interpret HPTE R fields into actual page size, RPN, and LP bits.
- `ptdump_show()` walks linear mappings, Linux pagetables, and vmemmap, while `ptdump_init()` registers `kernel_hash_pagetable` in debugfs when radix is not enabled.

## Control Flow
- The file first computes address markers for major kernel regions, then iterates linear-map ranges in the native page size and separately walks PGD/P4D/PUD/PMD/PTE structures for pagetable-backed regions.
- For each candidate effective address, it hashes the VPN, searches the primary then secondary HPTE group, decodes the entry, and prints both V and R side attributes plus base/actual page size.
- If Linux PTEs do not claim a hash mapping but an HPTE exists, it warns that the page was probably bolted before Linux page tables were established.

## Dependencies
- Depends on hash-MMU helpers, HPT layout globals, firmware feature tests, `plpar_pte_read_4()` for pseries LPARs, memblock, and page-table walkers.
- Shares memory-layout constants with the broader 64-bit PowerPC MM code and ptdump infrastructure.

## Integration Points
- Built only for `CONFIG_PPC_64S_HASH_MMU` with debugfs enabled, complementing the generic `kernel_page_tables` dump from `ptdump.c`.
- Uses the same region marker concept as `ptdump.c` but operates on HPTE state instead of just Linux PTE metadata.

## Risks
- The output can be stale or misleading if HPTE encoding rules or page-size tables change and this decoder is not updated.
- LPAR and native paths differ significantly; bugs may affect only one environment and be hard to spot without cross-platform coverage.
- The walker intentionally skips user-space and only inspects kernel-effective addresses, so it is not a complete HPT auditor.

## Test/Build Signals
- Runtime registration of `kernel_hash_pagetable` only when `!radix_enabled()` is the clearest signal that the file is active.
- Build gating through `CONFIG_PTDUMP_DEBUGFS` and `CONFIG_PPC_64S_HASH_MMU` is explicit in `ptdump/Makefile`.
- There are no tests in-tree here; useful validation is comparing debugfs HPTE output against known linear/vmalloc mappings on hash-MMU systems.
