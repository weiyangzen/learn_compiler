# Research: sources/linux/drivers/misc/sgi-gru/grutables.h

## Purpose

This header defines the GRU driver's central state model, statistics, resource constants, address macros, lock helpers, and cross-file function prototypes. It documents how VMA, thread, MM, GRU chiplet, and blade state relate.

## Important APIs/Data Structures

- `struct gru_stats_s` and `struct mcs_op_statistic` define driver and microcode operation counters.
- `struct gru_mm_struct` and `struct gru_mm_tracker` track per-mm ASIDs, active context bitmaps, invalidation state, and MMU notifier linkage.
- `struct gru_vma_data` stores mmap-level parameters and a list of per-thread GTS entries.
- `struct gru_thread_state` stores context ownership, placement, resource maps, saved GRU data, user stats, ASID/MM linkage, and refcounting.
- `struct gru_state` represents one GRU chiplet with resource bitmaps, ASID allocator state, active GTS slots, and IRQs.
- `struct gru_blade_state` groups chiplets on a blade and owns the kernel GTS plus async reservation state.
- Macros such as `GID_TO_GRU()`, `for_each_gru_on_blade()`, `for_each_cbr_in_allocation_map()`, `gseg_physical_address()`, and handle lock helpers are used throughout the driver.

## Control Flow

VMA private data points to a list of GTS objects. A GTS may be assigned to a `gru_state` context slot, where it consumes CBR/DSR maps and participates in the owning MM's ASID tracking. Blade state coordinates kernel contexts and context stealing across chiplets. TLB purge code walks `gru_mm_struct` bitmaps, context code updates `gru_state` and `gru_thread_state`, and procfs/debug code reads the same tables.

## Dependencies

The header includes Linux refcount, rmap, interrupt, mutex, wait, MMU notifier, and MM type support plus GRU hardware headers `gru.h`, `grulib.h`, and `gruhandles.h`. It assumes UV CPU physical ID encoding for socket/core helper macros.

## Integration Points

Every listed GRU C file depends on this header for shared structures and prototypes. User ioctl/mmap code, fault handling, TLB invalidation, kernel services, interrupts, dump support, and procfs all use the table definitions to coordinate state. The `STAT()` macro ties runtime behavior to procfs-visible counters.

## Risks

Because this header defines shared lock ownership comments and structure layout, drift between comments and implementation can create subtle races. Packed ASID tracker bitfields constrain ASID generation and bitmap sizes. `gru_state` resource maps are single-word bitmaps, so constants such as `GRU_CBR_AU` and `GRU_DSR_AU` must remain compatible. Inline handle locks use bit 1 of hardware handle memory, so misuse can corrupt hardware-visible state.

## Test/Build Signals

Build signals include all GRU objects compiling against these prototypes and constants. Runtime signals include coherent procfs status, successful context assignment/free without bitmap BUGs, MMU notifier flushes finding expected GIDs in `ms_asidmap`, and handle lock operations completing without CCH/TGH deadlock.
