# Research: sources/linux/tools/testing/selftests/kvm/lib/arm64/handlers.S

## Purpose
This assembly file provides the ARM64 guest exception vector table used by KVM selftests. It saves guest register state, routes exceptions to C handlers, restores state, and returns with `eret`.

## Important APIs/data structures
The visible symbol is `vectors` in `.entry.text`. The `save_registers` macro stores x0-x30 plus a synthetic SP value, ELR_EL1, and SPSR_EL1 into a stack frame matching the C `struct ex_regs` contract. `restore_registers` reverses the process and restores ELR/SPSR before `eret`. `HANDLER` emits per-vector stubs that call `route_exception(regs, vector)`.

## Control flow
The vector table is emitted as 16 0x80-aligned entries. EL1t vectors are treated as invalid and branch directly to `kvm_exit_unexpected_exception` without saving context. EL1h and EL0 sync/IRQ/FIQ/error vectors save state, pass the stack frame and vector number to C, restore registers, and return. The `vector` assembly variable increments as each table slot is generated.

## Dependencies
This file depends on ARM64 exception-vector alignment rules and on C functions `route_exception()` and `kvm_exit_unexpected_exception()` implemented in `processor.c`. The saved frame layout must match ARM64 selftest processor headers.

## Integration points
`vcpu_init_descriptor_tables()` programs `VBAR_EL1` to `vectors`. `vm_init_descriptor_tables()` allocates the handler table used by `route_exception()`. Tests install C handlers for selected vectors and exception classes.

## Risks
Register layout drift between assembly and C would corrupt handler arguments or restored state. The stored SP is diagnostic only and is not restored, so handlers cannot modify SP through the saved frame.

## Test/build signals
Build requires ARM64 assembler support. Runtime signal is indirect: tests that install exception handlers should return normally, while unhandled vectors produce `UCALL_UNHANDLED` and fail in host assertions.
