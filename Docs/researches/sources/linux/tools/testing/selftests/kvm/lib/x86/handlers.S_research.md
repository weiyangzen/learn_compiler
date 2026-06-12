# Research: sources/linux/tools/testing/selftests/kvm/lib/x86/handlers.S

## Purpose
Defines the x86-64 guest exception entry stubs used by KVM selftests. The stubs save register state, normalize stack layout, and dispatch to C `route_exception()`.

## Important APIs/Data Structures
- `handle_exception` is the common assembly entry that saves GPRs, passes `%rsp` as `struct ex_regs *`, calls `route_exception`, restores registers, discards vector and error code, and returns with `iretq`.
- `idt_handlers` is a `.rodata` array of wrapper addresses.
- `idt_handler_code` emits wrappers for vectors 0 through 255.
- The `HANDLERS` macro emits wrappers that push a synthetic error code for vectors without a hardware error code, push the vector, and jump to `handle_exception`.

## Control Flow
Each IDT entry points at one wrapper. The wrapper ensures the stack always contains vector and error-code slots, then jumps to the shared handler. The shared handler preserves GPRs, calls the C router, restores state, removes vector/error-code slots, and resumes the guest instruction stream through `iretq`.

## Dependencies
Depends on x86-64 ABI and a C symbol `route_exception()` implemented in the x86 processor helper. The processor helper also treats `idt_handlers` as an array when installing IDT entries.

## Integration Points
`processor.c` installs these stubs into guest IDTs during descriptor-table initialization. Guest exception handlers registered through `vm_install_exception_handler()` are reached through this assembly path.

## Risks
Stack layout must match `struct ex_regs` expectations in C. The error-code vector list must stay correct for x86 exceptions; a mismatch corrupts register interpretation or `iretq` return. The local numeric label `666` is intentional for collecting wrapper addresses.

## Test/Build Signals
Assembler/link success confirms symbols are available. Runtime signal is correct guest exception routing, especially tests that install breakpoint, interrupt, or page-fault handlers.
