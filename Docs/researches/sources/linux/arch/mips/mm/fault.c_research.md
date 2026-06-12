# Research: sources/linux/arch/mips/mm/fault.c

## Purpose
This file is the main MIPS page-fault handler, bridging raw exception state into Linux VM fault handling and signal delivery.

## Important APIs/Data Structures
The core entry points are `__do_page_fault()` and the assembly-visible wrapper `do_page_fault()`. Important data structures are the current `pt_regs`, `mm_struct`, `vm_area_struct`, the `FAULT_FLAG_*` state passed into `handle_mm_fault()`, and the `show_unhandled_signals` tunable that controls user-visible diagnostics.

## Control Flow
The handler first allows kprobes to intercept the fault, then special-cases vmalloc/module-space faults, refuses to take normal faults when running in interrupt or without an MM, and otherwise locks the relevant VMA and checks access permissions, including execute/read-inhibit behavior on CPUs with RI/XI support. It delegates real fault resolution to `handle_mm_fault()`, retries when asked, maps VM fault results to OOM/SIGBUS/SIGSEGV outcomes, and finally either signals userspace or tries an exception-table fixup before oopsing the kernel.

## Dependencies
It depends on the generic MM fault core, MIPS EPC/branch helpers, exception-table fixup support, and architecture-specific address-space boundaries such as `VMALLOC_START` and `MODULES_VADDR`. Visible compile-time dependencies include `<linux/context_tracking.h>`, `<linux/signal.h>`, `<linux/sched.h>`, `<linux/interrupt.h>`, `<linux/kernel.h>`, `<linux/errno.h>`, `<linux/string.h>`, `<linux/types.h>`, ....

## Integration Points
This file integrates generic Linux VM fault handling with MIPS-specific EPC semantics, vmalloc synchronization, execute/read-inhibit rules, exception-table recovery, and context-tracking entry/exit in the wrapper.

## Risks
The risk is high because this is a central fault path with many architecture-specific branches. Mistakes in vmalloc synchronization, EPC permission checks, or kernel-vs-user fault discrimination can either crash the kernel unnecessarily or incorrectly allow bad accesses to proceed.

## Test/Build Signals
Build signals are successful linkage of the `do_page_fault` symbol and the `NOKPROBE` annotations. Runtime signals include correct delivery of `SIGSEGV`/`SIGBUS`, correct vmalloc fault resolution, and stable kernel recovery through extable fixups when expected.
