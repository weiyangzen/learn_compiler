# Research: sources/linux/arch/nios2/mm/fault.c

## Purpose
This translation unit implements page-fault handling for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `do_page_fault`.
- Important macros and constants include `EXC_SUPERV_INSN_ACCESS`, `EXC_SUPERV_DATA_ACCESS`, `EXC_X_PROTECTION_FAULT`, `EXC_R_PROTECTION_FAULT`, `EXC_W_PROTECTION_FAULT`.
- The file is built around dependencies from `<linux/signal.h>`, `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/interrupt.h>`, `<linux/kernel.h>`, `<linux/errno.h>`.

## Control Flow
- The source is organized around `do_page_fault`, which appear in the order callers or boot paths consume them.
- Control flow includes switch-based decoding of architecture causes, flags, or operation selectors.
- An explicit retry path handles transient races or refault conditions before the code gives up.

## Dependencies
- Direct include dependencies are `<linux/signal.h>`, `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/interrupt.h>`, `<linux/kernel.h>`, `<linux/errno.h>`, `<linux/string.h>`, `<linux/types.h>`.

## Integration Points
- This file implements the runtime side of the MM headers in `sources/linux/arch/nios2/include/asm/`, especially page, pgtable, TLB, and uaccess definitions.
- It also interacts with Nios II exception and setup code in `sources/linux/arch/nios2/kernel/`, because faults and address-space transitions cross the kernel/MM boundary.

## Risks
- This file influences page tables, TLB state, fault handling, or user-memory access, so mistakes can cause hard-to-debug crashes, silent corruption, or security boundary failures.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `do_page_fault` is a direct build signal for this file.
- The strongest runtime signal is a clean boot plus stable exception, syscall, and signal behavior on the target architecture.
