# Research: sources/linux/arch/powerpc/mm/book3s64/hash_4k.c

## Purpose
Implements PPC64 hash-MMU insertion/update logic for 4K pages. It converts a Linux PTE and access type into a corresponding HPTE, updating permissions when possible and inserting into the primary or secondary hash group when needed.

## Important APIs/Data Structures
The main API is `__hash_page_4K(...)`. Important data and helper APIs include `real_pte_t`, `H_PAGE_BUSY`, `H_PAGE_HASHPTE`, `pte_xchg()`, `check_pte_access()`, `htab_convert_pte_flags()`, `hpt_vpn()`, `pte_get_hash_gslot()`, and the `mmu_hash_ops` function table for HPTE update/insert/remove operations.

## Control Flow
The function atomically marks the Linux PTE busy and accessed/dirty, derives the hash-page-table flags, tries to update an existing HPTE if one may already exist, and otherwise inserts a new HPTE into the primary hash group or the secondary group. If both groups are full it evicts one and retries; hypervisor insertion failure restores the old PTE and returns `-1`. On success it stores the HPTE slot index into the Linux PTE and clears the busy bit.

## Dependencies
Depends on PPC64 hash-MMU internals from `internal.h`, architecture MMU helpers, and the `mmu_hash_ops` backend implemented elsewhere.

## Integration Points
This file is the 4K-page specialization chosen by `book3s64/Makefile`. It integrates with the wider PPC64 hash fault path and the architecture’s HPTE management backend.

## Risks
Concurrency and partial-failure handling are the main risks: the busy-bit protocol, HPTE update-vs-insert decision, and restore path on hypervisor failure all need to stay atomic and consistent. Page-size-specific assumptions also make this file sensitive to future refactors that try to unify 4K and 64K paths.

## Test/Build Signals
Build signal is explicit: `obj-$(CONFIG_PPC_4K_PAGES) += hash_4k.o` inside the PPC64 hash-MMU block. No self-test is present in the listed subset.
