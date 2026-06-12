# Research: sources/linux/arch/microblaze/mm/fault.c

## Purpose
Implements MicroBlaze page-fault handling, including kernel-fault fixups and user-signal generation.

## Important APIs/Data Structures
Defines `store_updates_sp()`, `bad_page_fault()`, and `do_page_fault()`. Maintains `pte_misses` and `pte_errors` counters. Uses `struct vm_area_struct`, `struct mm_struct`, and `vm_fault_t`.

## Control Flow
`do_page_fault()` records fault address and ESR, special-cases kernel faults above `TASK_SIZE`, normalizes the write/read classification for instruction faults, and refuses to proceed without a usable `mm`/fault handler context. It then tries to acquire `mmap_lock`, with a special deadlock-avoidance path for kernel faults outside exception-table-protected regions. The function locates the relevant VMA, handles stack growth with a MicroBlaze-specific “store updates SP” heuristic, checks access rights, calls `handle_mm_fault()`, and then routes retry, OOM, SIGBUS, SIGSEGV, or kernel-oops outcomes as needed.

## Dependencies
Depends on exception tables, MM core fault helpers, performance event accounting, and architecture ESR semantics.

## Integration Points
Called from data/instruction page-fault assembly traps in `entry.S` and from exception paths in `hw_exception_handler.S`.

## Risks
This file mixes architecture ESR decoding, VMA growth policy, and kernel fault fixups. Any mistake can produce deadlocks, runaway stack growth, or fatal kernel faults instead of recoverable user signals.

## Test/Build Signals
Runtime signals include `pte_misses`/`pte_errors` accounting, kernel oopses through `bad_page_fault()`, and correct user `SIGSEGV`/`SIGBUS` behavior.
