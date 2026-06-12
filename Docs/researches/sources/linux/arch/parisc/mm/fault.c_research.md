# Research: sources/linux/arch/parisc/mm/fault.c

## Purpose
Implements PARISC page-fault classification and recovery, including access-type decoding, exception-table fixups, user/kernel fault routing, and special handling for non-access data TLB faults.

## Important APIs/Data Structures
Main exported routines: `parisc_acctyp()`, `fixup_exception()`, `trap_name()`, `do_page_fault()`, and `handle_nadtlb_fault()`.
Important data: `trap_description[]`, `show_unhandled_signals`, `struct pt_regs`, `struct vm_area_struct`, `vm_fault_t fault`, and access flags such as `VM_READ`, `VM_WRITE`, and `VM_EXEC`.
Instruction decoding helpers: `bit22set`, `bits23_25set`, `isGraphicsFlushRead`, and `BITSSET`.

## Control Flow
`parisc_acctyp()` decodes the faulting instruction word to infer read/write/execute intent. `fixup_exception()` searches exception tables and rewrites the interrupted register state for recoverable kernel uaccess faults. `do_page_fault()` is the main fault handler: it validates task/mm context, computes fault flags, finds or expands the relevant VMA, calls `handle_mm_fault()`, and maps the result into retry, SIGSEGV, SIGBUS, OOM, or fatal-kernel-fault outcomes.
`handle_nadtlb_fault()` separately emulates or nullifies selected non-access DTLB-faulting instructions such as cache flushes, probes, and `LPA`, updating registers and nullification bits in the saved PSW as needed.

## Dependencies
Direct includes: core MM, scheduler, extable, uaccess, hugetlb, perf, and `<asm/traps.h>`.
The file depends on generic fault machinery such as `handle_mm_fault()`, `search_exception_tables()`, signal helpers, perf page-fault accounting, and PARISC register-layout details in `struct pt_regs`.

## Integration Points
This is the central bridge between PARISC hardware trap delivery and Linux MM fault resolution. It consumes trap codes from low-level assembly/trap handlers, consults architecture instruction encoding, and then hands control to generic Linux VM logic or signal delivery.
Its exception-table and non-access fault paths also support safe kernel uaccess sequences and PARISC-specific probe/cache instructions.

## Risks
Instruction decoding errors in `parisc_acctyp()` can cause permission checks to use the wrong access mode. `do_page_fault()` is also sensitive to locking and retry semantics, and `handle_nadtlb_fault()` directly mutates saved registers and PSW bits, so mistakes there can corrupt resumed execution.

## Test/Build Signals
Build signal: clean linkage against the generic MM fault path and extable support.
Behavioral signals: correct SIGSEGV vs SIGBUS classification, working `get_user()`/`put_user()` fixups, proper stack growth, correct retry behavior under mmap contention, and successful emulation/nullification of non-access TLB-faulting instructions.
