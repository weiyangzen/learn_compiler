# Research: sources/linux/arch/powerpc/include/asm/book3s/64/mmu-hash.h

## Purpose
Defines the hardware-facing details of the 64-bit Book3S hash MMU: SLB fields, HPTE encodings, page-size translation tables, VSID construction, hash context layout, and hash fault/insert interfaces.

## Important APIs/Data Structures
Important content includes SLB/HPTE bit macros, `struct mmu_hash_ops`, `struct hash_pte`, page-size conversion helpers like `shift_to_mmu_psize()`, `mmu_psize_to_shift()`, `get_sllp_encoding()`, HPTE encode/decode helpers, `hpte_insert_repeating()`, hash fault entry points (`hash_page*`, `low_hash_fault`, `__hash_page_huge`, etc.), SLB management APIs, `struct hash_mm_context`, and VSID helpers such as `get_vsid()`/`get_kernel_vsid()`.

## Control Flow
The header lays out the runtime flow used elsewhere: virtual addresses are mapped to segment size and VSID, then hashed into HPTE groups, while SLB state tracks segment translations. Fault handlers and insert/update helpers use the encode/decode functions here to build HPTE V/R words, select page-size encodings, and manage user/kernel contexts and slice tables.

## Dependencies
Depends on page, task-size, CPU-feature, slice, and pgtable headers plus external hash fault/SLB implementations. Many definitions are config-sensitive, including subpage protection, hash-vs-radix coexistence, and platform-specific initialization hooks.

## Integration Points
This is the central hardware contract for PPC64 hash mode, consumed by fault handlers, TLB/HPTE maintenance, SLB management, context switch code, and the higher-level MMU wrapper in `mmu.h`.

## Risks
The file encodes architectural translation rules directly, so any drift from ISA semantics can break the whole MMU. Context/VSID math, page-size tables, and old/new HPTE format conversion are especially subtle maintenance areas.

## Test/Build Signals
Build signals are successful compilation of PPC64 hash-MMU code paths and correct symbol linkage for the many externs. Runtime signals include stable boot, correct faults, SLB reloads, and hash insert/flush behavior on supported systems.
