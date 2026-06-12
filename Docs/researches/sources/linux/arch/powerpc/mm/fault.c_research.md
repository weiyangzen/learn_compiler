# Research: sources/linux/arch/powerpc/mm/fault.c

## Purpose
Contains the primary PowerPC page-fault handler and related bad-fault reporting logic. It translates hardware fault status into VMA checks, `handle_mm_fault()` calls, signal delivery, kernel oopses, KUAP/KUEP enforcement, and architecture-specific segment fault handling.

## Important APIs and Data Structures
- Core entry points are `do_page_fault`, `hash__do_page_fault()`, `bad_page_fault()`, `do_bad_page_fault_segv`, and `do_bad_segment_interrupt`.
- Internal helpers include `___do_page_fault()`, `access_error()`, `access_pkey_error()`, `mm_fault_error()`, `bad_kernel_fault()`, and several signal-construction helpers.
- Inputs are `struct pt_regs`, `struct mm_struct`, `struct vm_area_struct`, DSISR/ESR/SRR1 bits, perf accounting hooks, and PowerPC-specific KUAP/pkey helpers.

## Control Flow
The handler first filters debugger/kprobe cases and truly bad hardware-fault encodings, then sanity-checks user-vs-kernel access and blocks impossible kernel faults early. For valid process-context faults it enables interrupts as appropriate, attempts an RCU VMA lookup for user faults, falls back to `mmap_lock` lookup on retry or unsupported cases, checks VMA permissions and pkeys, and finally calls `handle_mm_fault()`.

Fault results split into retry, completed, error, or success paths. Kernel-side failures are converted either through exception-table fixups or into `die()` paths via `bad_page_fault()`, while user-side failures become `SIGSEGV`, `SIGBUS`, or OOM handling. Book3S64 segment interrupts are routed here after radix geometry failures or hash SLB-fault errors.

## Dependencies
Depends on broad kernel MM infrastructure, exception tables, perf, context tracking, kfence, pkeys, KUAP/KUEP helpers, and PowerPC trap/status definitions. The code is highly configuration-sensitive across BookE, 8xx, Book3S hash, and radix variants.

## Integration Points
This is the architecture landing point for storage/instruction faults and therefore couples to almost every virtual-memory feature: THP, hugetlb, pkeys, kfence, copy_to/from_user fixups, lazy icache handling, and segment-miss logic. The coprocessor fault path in `copro_fault.c` explicitly mirrors part of this behavior.

## Risks
The file encodes subtle architecture differences in what constitutes write, execute, prot, or bad faults. Errors in the fast RCU-VMA path, KUAP classification, or signal-vs-oops decision logic can turn recoverable faults into panics or hide genuine kernel bugs.

## Test and Build Signals
The presence of `NOKPROBE_SYMBOL(___do_page_fault)` shows instrumentation sensitivity. Key behavior is gated by `CONFIG_PPC_BOOK3S_64`, `CONFIG_BOOKE`, `CONFIG_PPC_SMLPAR`, `CONFIG_MEMORY_FAILURE`, `CONFIG_KFENCE`, and pkey support.
