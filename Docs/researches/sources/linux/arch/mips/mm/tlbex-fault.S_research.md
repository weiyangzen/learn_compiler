# Research: sources/linux/arch/mips/mm/tlbex-fault.S

## Purpose
Defines the assembly slowpath entry points that runtime-generated TLB handlers jump to when a fault cannot be resolved in the fastpath.

## Important APIs/data structures
- Macro `tlb_do_page_fault write` emits `tlb_do_page_fault_0` and `tlb_do_page_fault_1`.
- Each handler saves the full exception frame, reads `CP0_BADVADDR`, records it in `PT_BVADDR(sp)`, and calls `do_page_fault`.
- Uses `SAVE_ALL`, `KMODE`, `ret_from_exception`, and PT register-frame layout macros.

## Control flow
Each generated function enters as an exception frame, saves registers, captures the bad virtual address, passes the stack frame pointer and a read/write flag to `do_page_fault`, then returns through the normal exception-exit path.

## Dependencies
Depends on CP0 register names, stackframe macros, and the generic MIPS page-fault handler `do_page_fault`.

## Integration points
`tlbex.c` hardcodes jumps to `tlb_do_page_fault_0` for load faults and `tlb_do_page_fault_1` for store/modify faults whenever the synthesized fastpath cannot validate or update a PTE directly.

## Risks
These handlers are the correctness backstop for every generated TLB fastpath. Any mismatch with the expected trap-frame layout or calling convention would break page-fault recovery globally.

## Test/build signals
There are no standalone tests; the main signal is that fastpath builders in `tlbex.c` reference these symbols directly. They are exercised on any fault that falls off the generated fastpath.
