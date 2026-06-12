# Research: sources/linux/drivers/misc/sgi-gru/grufault.c

## Purpose
Handles GRU-detected TLB misses and exceptions, both from hardware interrupts and from userspace "call OS" polling paths.

## Important APIs/Data Structures
Exports or provides `gru_find_vma()`, `gru0_intr()`, `gru1_intr()`, `gru_intr_mblade()`, `gru_handle_user_call_os()`, `gru_get_exception_detail()`, `gru_user_unload_context()`, `gru_user_flush_tlb()`, `gru_get_gseg_statistics()`, and `gru_set_context_option()`. It works with `struct gru_thread_state`, `struct gru_state`, `struct gru_tlb_fault_handle`, fault maps, CBE state, and GRU mm tracking structures defined outside this listed subset.

## Control Flow
Interrupt handlers clear per-CPU fault maps, complete async done events, find the context from TFH state, and attempt atomic TLB drop-ins under `mmap_read_trylock()`. If atomic handling cannot proceed, TFH is switched to user polling mode. User call-OS handling locates and locks the GSEG thread state, checks placement/reload needs, and performs non-atomic drop-in with wait-queue coordination. Helper paths translate virtual addresses to physical/GPA pages, preload TLBs for BCOPY, report exceptions, unload contexts, flush TLB ranges, and update context options.

## Dependencies
Depends on MM/VMA/page-table APIs, hugetlb, security capabilities, UV hub address translation, GRU handles/instructions, and GRU table/service functions outside this file.

## Integration Points
Connected to IRQ setup in `grufile.c`, instruction definitions in `gru_instructions.h`, handle operations in `gruhandles.c`, and ioctl dispatch in `grufile.c`. It is the main bridge between user GSEG mappings and hardware TLB fault recovery.

## Risks
Fault handling is concurrency-heavy: mmap locks, context locks, range invalidation flags, hardware-owned TFH state, and cache flushes must align. Atomic PTE lookup only handles limited page-table cases, falling back to user polling when necessary. Incorrect VMA or ASID handling can drop translations into the wrong GRU context.

## Test/Build Signals
Runtime validation needs real or emulated UV/GRU hardware. Signals include TLB miss counters, successful FMM and UPM drop-ins, exception detail retrieval, context unload/flush ioctls, and absence of stale TFH/CBE state under concurrent unmap.
