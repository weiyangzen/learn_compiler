# Research: sources/linux/arch/hexagon/mm/vm_fault.c

## Purpose
This file implements Hexagon page-fault and protection-fault handling. It translates architecture fault causes into Linux MM fault processing, exception-table recovery, signal delivery, or fatal kernel fault outcomes.

## Important APIs/Data Structures
The main helper is `do_page_fault(unsigned long address, long cause, struct pt_regs *regs)`, and the exported trap entry points are `read_protection_fault()`, `write_protection_fault()`, and `execute_protection_fault()`. The local cause classification macros `FLT_IFETCH`, `FLT_LOAD`, and `FLT_STORE` describe the access type.

## Control Flow
Each access-type wrapper calls into `do_page_fault()`, which determines whether the fault came from user or kernel mode, looks up the current `mm`, invokes generic fault resolution, retries when appropriate, consults exception tables for kernel fault fixups, and otherwise signals or kills. The labeled paths `retry`, `bad_area`, `bad_area_nosemaphore`, and `no_context` show the major recovery branches.

## Dependencies
The file depends on trap and VM-fault architecture headers plus generic uaccess, MM, signal, extable, hardirq, and perf-event headers. It needs correct cause codes from `traps.c` and correct register state from the entry assembly.

## Integration Points
`traps.c` routes address-protection exceptions here, generic MM resolves the actual page faults, and user-mode fault outcomes feed into signal delivery paths. The exception-table integration also supports uaccess helpers and other kernel probing code.

## Risks
Fault handlers are extremely sensitive because they must distinguish recoverable user faults, recoverable kernel fixups, and fatal kernel bugs without losing locks or corrupting state. Errors here can create spurious SIGSEGVs, recursive faults, or silent kernel-memory misuse.

## Test/Build Signals
Compile coverage is unconditional. Runtime signals include correct handling of demand paging, user access violations, kernel uaccess fixups, and executable/read/write protection faults.
