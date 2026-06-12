# Research: sources/linux/arch/powerpc/mm/book3s32/hash_low.S

## Purpose
Contains the low-level assembler routines that manipulate the 32-bit Book3S hash page table. It handles hash-page faults, explicit HPTE insertion, HPTE creation, and hash-entry flushing in contexts where C code cannot safely do the work.

## Important APIs/Data Structures
Key exported entry points are `hash_page`, `add_hash_page`, `create_hpte`, and `flush_hash_pages`. Important data conventions include Linux PTE flag words, `_PAGE_HASHPTE`, `mmu_hash_lock`, patched constants referenced through `patch__hash_page_*` and `patch__flush_hash_*`, and real-mode/physical addressing via `tophys`.

## Control Flow
`hash_page` services a fault by locating the relevant Linux PTE, checking access rights, atomically setting accessed/dirty/hash flags, and tailing into `create_hpte`. `add_hash_page` is the proactive insertion path used after page faults are resolved in C. `flush_hash_pages` walks page-table entries and invalidates the matching HPTEs. Several parts run with interrupts and/or data translation disabled to avoid recursive faults.

## Dependencies
Depends on PowerPC assembly helpers, page-table layout headers, CPU feature fixups, and runtime patching from `mmu.c` that fills in hash-table base/mask constants.

## Integration Points
This file is tightly coupled to `mmu.c` and `tlb.c`: `MMU_init_hw_patch()` patches instruction sites here, while C-level page-fault and TLB code call the exported assembler routines.

## Risks
This is concurrency- and MMU-state-sensitive code. Locking, real-mode transitions, and atomic PTE updates must all stay correct on SMP, and any drift between patched constants here and hash-table allocation in `mmu.c` will corrupt address translation.

## Test/Build Signals
Build signal comes from `book3s32/Makefile`, which includes this file for 604-class Book3S32 builds. There is no dedicated self-test in the provided subset.
