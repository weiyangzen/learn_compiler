# Research: sources/linux/arch/powerpc/include/asm/book3s/32/mmu-hash.h

## Purpose
Defines the 32-bit Book3S hash-MMU model: BAT encodings, segment-register protection bits, hash PTE layout, and context/VSID helpers. It is the foundational MMU contract for classic PPC32 hash translation.

## Important APIs/Data Structures
Important definitions include BAT size/protection macros, `BAT_PHYS_ADDR()/PHYS_BAT_ADDR()`, `struct ppc_bat`, `struct hash_pte`, `CTX_TO_VSID()`, `mm_context_t`, patch-site externs for hash fault/flush code, user-segment update helpers, and exported helpers like `update_bats()`, `find_free_bat()`, and `bat_block_size()`.

## Control Flow
Assembler macros update user segment registers four at a time and optionally issue `isync` on 604-class hash-table CPUs. In C, context IDs are transformed into VSIDs, segment registers are updated per active user region, and MMU constants declare 4K virtual pages with 256M linear BAT mappings.

## Dependencies
Depends on PowerPC segment-register hardware, optional 64-bit physical addressing, task-size definitions, and external assembly hash fault/flush implementations. Several features are config-gated such as KUEP initialization and 604-specific sync behavior.

## Integration Points
Used by low-level PPC32 hash page-fault handlers, context switch code, BAT setup, and KUAP/KUEP support. It defines the data and constants those runtime paths share.

## Risks
This header mirrors hardware behavior closely, so wrong bit encodings or VSID formulas can break address translation globally. The mixture of assembler macros, patch sites, and config-specific behavior also makes maintenance error-prone.

## Test/Build Signals
Build signal is successful compilation/assembly of PPC32 Book3S MMU code. Runtime validation comes from basic address translation, BAT mappings, and fault handling on real PPC32 hash-MMU systems.
