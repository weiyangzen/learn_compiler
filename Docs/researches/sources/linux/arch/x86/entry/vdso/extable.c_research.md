# Research: sources/linux/arch/x86/entry/vdso/extable.c

## Purpose
Implements exception fixup for faults that occur inside mapped x86 vDSO code. It lets selected vDSO instructions recover by redirecting RIP to a fixup handler inside the same image.

## Important APIs/Data Structures
The central interface is `fixup_vdso_exception(struct pt_regs *regs, int trapnr, unsigned long error_code, unsigned long fault_addr)`. It walks an array of `struct vdso_exception_table_entry { int insn, fixup; }` referenced from the current task’s `mm->context.vdso_image`.

## Control Flow
The function first rejects `#DB` and `#BP` because the SGX-related use case cannot safely disambiguate enclave-originated debug traps. It then checks that a vDSO is mapped, computes the runtime base of the image’s exception table, linearly scans the entries, and if RIP matches an `insn` offset, rewrites RIP to the corresponding `fixup` offset and passes trap details in `di/si/dx`.

## Dependencies
Depends on per-mm x86 vDSO metadata in `mm->context`, current task access, trap-number constants, and the `vdso_image` structure supplied elsewhere in the architecture. It pairs with the assembly/C macros in `extable.h` and with vDSO code such as `vsgx.S` that emits `__ex_table` entries.

## Integration Points
This is the runtime half of x86 vDSO exception handling. It integrates low-level trap handling with user-mapped vDSO code, especially SGX enclave entry where specific faulting instructions need structured recovery inside the vDSO.

## Risks
Because it rewrites user RIP during exception handling, bad offsets or a stale exception-table format would redirect execution to nonsense addresses. The linear scan is acceptable because tables are small, but the absence of `#DB/#BP` support is a deliberate limitation that callers must respect.

## Test/Build Signals
Build signals are correct embedding of exception-table metadata into the vDSO image structures and successful linkage of callers. Runtime signals are that faulting vDSO instructions, especially SGX-related ones, recover through their intended fixup handlers instead of killing the process unexpectedly.
