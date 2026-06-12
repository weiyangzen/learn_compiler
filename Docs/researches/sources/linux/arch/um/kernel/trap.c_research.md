# Research: sources/linux/arch/um/kernel/trap.c

## Purpose
- Handles UML page faults and segmentation faults by bridging Linux VM fault logic to SKAS fault records.

## Important APIs/Data Structures
- The file is mostly structural; its main data is section layout or object-list metadata rather than callable APIs.

## Control Flow
- `handle_page_fault()` is a careful copy of generic Linux fault logic that avoids deadlocking on kernel faults by conditionally taking the mmap lock and retrying VM faults.
- `segv()` classifies fault origin, prints diagnostics for unhandled user faults, and escalates impossible kernel faults through `bad_segv()` or fatal SIGSEGV handling.

## Dependencies
- Direct includes reference: `<linux/mm.h>`, `<linux/sched/signal.h>`, `<linux/hardirq.h>`, `<linux/module.h>`, `<linux/uaccess.h>`, `<linux/sched/debug.h>`, `<asm/current.h>`, `<asm/tlbflush.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Fault handling intentionally diverges from generic kernel exception-table behavior, so regressions can deadlock or misclassify kernel faults instead of recovering.
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.
- Address-space synchronization bugs can leak stale mappings or turn host errors into guest memory corruption.

## Test/Build Signals
- The file is 430 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
