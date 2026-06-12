# Research: sources/linux/arch/arm64/mm/extable.c

## Purpose
This file implements ARM64 exception-table fixup logic for recoverable faults, especially uaccess and unaligned-load fixups.

## Important APIs/Data Structures
The main APIs are `insn_may_access_user()` and `fixup_exception()`. Important data structures are `struct exception_table_entry`, the encoded `ex->type`/`ex->data` fields, and the active `struct pt_regs` being repaired.

## Control Flow
`insn_may_access_user()` searches exception tables and determines whether a faulting instruction is an expected user-access site, with special handling for copy direction in `EX_TYPE_UACCESS_CPY`. `fixup_exception()` looks up the current PC, dispatches by exception-table type, and either rewrites registers/PC for recovery or falls into `BUG()` for unknown types.

## Dependencies
It depends on the generic exception-table API, ARM64 ESR decoding, uaccess helpers, and ptrace register accessors. Uaccess assembly in `clear_user.S`, `copy_from_user.S`, and `copy_to_user.S` relies on the fixup machinery this file interprets.

## Integration Points
[`sources/linux/arch/arm64/mm/fault.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/fault.c) calls `fixup_exception()` for kernel faults and `insn_may_access_user()` when deciding whether a kernel-mode permission fault on user memory is acceptable.

## Risks
A bad fixup here converts recoverable faults into crashes or, worse, silently resumes at the wrong PC with the wrong register contents. The unaligned zeropad handler is especially delicate because it partially synthesizes load results.

## Test/Build Signals
Signals are successful uaccess fault recovery, correct partial-copy behavior, and proper kernel fault rejection when an instruction is outside annotated uaccess regions.
