# Research: sources/linux/arch/arm/mm/fault.c

## Purpose
- Implements the main ARM abort/page-fault handling logic for user faults, kernel faults, vmalloc faults, and fault-status dispatch registration.

## Important APIs/Data Structures
- User-visible helpers `show_pte`, `do_bad_area`, `do_DataAbort`, `do_PrefetchAbort`, and registration helpers `hook_fault_code`, `hook_ifault_code`.
- Core internal handlers `__do_kernel_fault`, `__do_user_fault`, `do_kernel_address_page_fault`, `do_page_fault`, `do_translation_fault`, `do_sect_fault`, and `vmalloc_fault`.
- Fault-dispatch tables built around `struct fsr_info`, plus `early_abort_handler`, `early_abt_enable`, and init hook `exceptions_init`.

## Control Flow
- Abort entry code decodes the fault status register and dispatches to data or instruction abort handlers registered in the FSR tables.
- `do_page_fault` is the central slow path: it filters kprobe faults, separates kernel-space addresses, conditionally enables interrupts, validates context, checks TTBR0 PAN state, acquires the appropriate VMA lookup lock path, and calls `handle_mm_fault` with correct read/write/exec flags.
- Kernel-space faults can sometimes be satisfied by `vmalloc_fault`, by exception-table fixups, or by KFENCE translation-fault handling; otherwise the code escalates to `die_kernel_fault`.
- User faults become `SIGSEGV` or `SIGBUS` with thread error metadata filled in, while normal successes return after the MM core resolves the fault.

## Dependencies
- Depends on generic Linux MM fault machinery, signals, perf page-fault accounting, kprobes, extable support, and optional KFENCE.
- Uses ARM-specific FSR decoding from `fault.h`, TLB helpers, TTBR0 PAN support, and page-table inspection helpers.

## Integration Points
- Sits directly on the architecture exception-entry path for data and prefetch aborts.
- Consumes FSR tables from `fsr-2level.c` or `fsr-3level.c` and cooperates with `extable.c` recovery, `fault-armv.c` MMU cache updates, and generic `handle_mm_fault`.
- Boot init `exceptions_init` installs early/default abort behavior before normal execution proceeds.

## Risks
- This is another critical MM file: lock ordering, interrupt-state handling, and fault-status decoding must all stay correct in contexts ranging from user faults to nested kernel aborts.
- Any regression can turn a recoverable userspace fault into a kernel oops or can incorrectly allow kernel uaccess while TTBR0 PAN is disabled.
- Vmalloc fault repair is intentionally low-level and architecture-format sensitive, especially on non-LPAE ARM where one Linux PGD entry covers two hardware entries.

## Test/Build Signals
- Build behavior varies with `CONFIG_MMU`, `CONFIG_CPU_TTBR0_PAN`, `CONFIG_KFENCE`, `CONFIG_THUMB2_KERNEL`, and FSR-table selection.
- Runtime signals include oops diagnostics, page-fault perf events, SIGSEGV/SIGBUS behavior, and boot logs from exception setup.
