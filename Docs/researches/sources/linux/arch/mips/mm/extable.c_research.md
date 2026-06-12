# Research: sources/linux/arch/mips/mm/extable.c

## Purpose
This file provides the MIPS architecture implementation of exception-table fixups.

## Important APIs/Data Structures
The only exported behavior is `fixup_exception(struct pt_regs *regs)`, which consumes `struct exception_table_entry` records returned by `search_exception_tables()` and rewrites `regs->cp0_epc` to the fixup target.

## Control Flow
Control flow is intentionally minimal: look up the current exception PC via `exception_epc(regs)`, and if a matching exception-table entry exists, advance EPC to `nextinsn` and report success. Otherwise return failure so the caller can take the normal fault path.

## Dependencies
It depends on the generic Linux exception-table search code and the MIPS branch/EPC helpers that determine the faulting instruction address. Visible compile-time dependencies include `<linux/extable.h>`, `<linux/spinlock.h>`, `<asm/branch.h>`, `<linux/uaccess.h>`.

## Integration Points
This helper is used by the page-fault path and by any other low-level exception handling that wants the standard Linux extable recovery mechanism on MIPS.

## Risks
The risk is architectural correctness of the PC used for lookup and resume. If the wrong EPC is searched or written back, fixups for copy-to/from-user and similar guarded accesses can land in the wrong instruction stream and turn recoverable faults into silent corruption.

## Test/Build Signals
Build signals are clean compilation against the generic extable APIs. Runtime signals are successful recovery from expected faulting kernel accesses that rely on extable entries rather than crashing the kernel.
