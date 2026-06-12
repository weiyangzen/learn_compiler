# Research: sources/linux/tools/testing/selftests/kvm/lib/riscv/handlers.S

## Purpose
This assembly file provides the RISC-V guest exception vector used by KVM selftests. It saves processor context, calls the C exception router, restores context, and returns with `sret`.

## Important APIs/data structures
The visible symbol is `exception_vectors`. The `save_context` macro allocates space for 36 doublewords, saves x1-x31, and stores `sepc`, `sstatus`, `stval`, and `scause`. The `restore_context` macro restores the saved CSRs and registers.

## Control flow
On exception entry, `exception_vectors` saves the context to the guest stack, passes the stack pointer in `a0` to `route_exception()`, restores the context, and executes `sret`. The C handler can inspect or modify the saved `pt_regs` frame before return.

## Dependencies
The file depends on RISC-V CSR names from `<asm/csr.h>` and on `route_exception()` from the RISC-V processor support file. The saved layout must match the C register frame definition.

## Integration points
`vcpu_init_vector_tables()` programs `stvec` to `exception_vectors`; `vm_init_vector_tables()` allocates the handler table used by the router. RISC-V tests install sync or interrupt handlers through processor helpers.

## Risks
The vector assumes a valid guest stack at exception time. Any layout mismatch with C `struct pt_regs` breaks handler dispatch or state restoration.

## Test/build signals
Build requires RISC-V assembly support. Runtime validation occurs when tests take guest exceptions or interrupts and successfully return from installed handlers.
