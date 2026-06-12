# Research: sources/linux/tools/testing/selftests/kvm/lib/loongarch/exception.S

## Purpose
This assembly file provides LoongArch guest exception entry code for KVM selftests. It handles TLB refill and general exceptions, saves guest register state, calls C exception routing, and returns to the guest.

## Important APIs/data structures
Visible symbols are `handle_tlb_refill` and `handle_exception`. The `save_gprs` and `restore_gprs` macros save and restore all general-purpose registers except the base register. The stack frame layout uses offsets such as `PC_OFFSET_EXREGS`, `ESTAT_OFFSET_EXREGS`, `BADV_OFFSET_EXREGS`, and `PRMD_OFFSET_EXREGS` from `processor.h`.

## Control flow
`handle_tlb_refill` is 4K-aligned and runs a hardware page-table walk sequence using `lddir`, `ldpte`, and `tlbfill`, preserving `t0` through `LOONGARCH_CSR_TLBRSAVE`. `handle_exception` saves the original stack in `KS0`, switches to the exception stack in `KS1`, allocates an exception register frame, saves GPRs and key CSRs, calls `route_exception(sp)`, restores ERA/PRMD and GPRs, restores the original stack, and returns with `ertn`.

## Dependencies
The file depends on LoongArch CSR names and exception-frame constants from `processor.h`. The C function `route_exception()` is implemented in the LoongArch processor support file.

## Integration points
`loongarch_vcpu_setup()` programs `TLBRENTRY` with the physical address of `handle_tlb_refill` and `EENTRY` with the virtual address of `handle_exception`. Installed C handlers receive the saved frame produced here.

## Risks
Both exception entry points must remain 4K-aligned. Any mismatch between assembly frame layout and C `struct ex_regs` handling corrupts exception dispatch. The refill path assumes the configured page-walk CSRs match the selftest page table format.

## Test/build signals
Build requires LoongArch assembler support. Runtime validation comes from guest exception tests and from normal page-enabled guest execution, which relies on refill handling.
