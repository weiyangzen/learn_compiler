# Research: sources/linux/arch/s390/mm/fault.c

## Purpose
Implements the main s390 page-fault and protection-fault handlers, including kernel/user fault classification, fault reporting, MM fault retries, and secure-storage handling for protected virtualization.

## Important APIs/Data Structures
- `union teid`: decoded from `regs->int_parm_long` to classify address space, fault address, and access type.
- Entry points: `do_protection_exception()`, `do_dat_exception()`, and under KVM `do_secure_storage_access()`.
- Helper/reporting functions: `is_kernel_fault()`, `get_fault_address()`, `fault_is_write()`, `dump_pagetable()`, `dump_fault_info()`, `report_user_fault()`.
- `fixup_exception()`: consulted before treating a kernel fault as fatal.
- Sysctl knob `kernel/userprocess_debug` backed by `show_unhandled_signals`.

## Control Flow
Trap entry lands in `do_protection_exception()` or `do_dat_exception()`. Protection faults may rewind the PSW and validate TEID special cases before deferring to `do_exception()`. `do_exception()` clears single-step state, handles kprobe faults, classifies kernel versus user context, emits perf page-fault events, then attempts an RCU VMA lock fast path followed by the full mmap lock path with retry handling through `handle_mm_fault()`. Error outcomes map to OOM handling, `SIGSEGV`, `SIGBUS`, or fatal kernel diagnostics. Under KVM, secure-storage faults additionally try UV-specific folio conversion or userspace accessibility repair before signaling failure.

## Dependencies
- Core MM fault interfaces: `handle_mm_fault()`, VMA locking helpers, `pagefault_out_of_memory()`.
- s390 trap/fault metadata from `asm/fault.h`, `asm/ptrace.h`, lowcore ASCE state, and TEID facilities.
- Extable recovery, kprobes, KFENCE, perf, and optional UV/KVM support.

## Integration Points
- Central architecture fault entry for both kernel and userspace accesses.
- Feeds diagnostics via `show_regs()`, page-table dumps, and ratelimited user-fault logging.
- Cooperates with extables, KFENCE, and UV protected-virtualization hooks.

## Risks
- TEID validity rules and facility-dependent write detection are architecture-specific; mistakes here misclassify faults.
- The mix of RCU VMA locking, mmap locking, and retry flags is subtle and easy to regress.
- Fatal-path reporting dereferences page tables through nofault helpers; it must stay aligned with ASCE/table encodings.

## Test/Build Signals
- `arch_initcall(init_s390_fault_sysctls)` registers the debug sysctl.
- `NOKPROBE_SYMBOL` marks core handlers as probe-safe boundaries.
- Behavior is primarily validated indirectly through fault recovery, signal delivery, and crash diagnostics rather than dedicated tests.
