# Research: sources/linux/arch/x86/include/uapi/asm/ptrace.h

## Purpose
Defines the userspace-visible `struct pt_regs` layout for 32-bit and 64-bit x86 and ties it to ptrace ABI conventions.

## Important APIs/Data Structures
The central API is `struct pt_regs` in both i386 and x86_64 forms, with includes of `ptrace-abi.h` and `processor-flags.h` to align indices and flag semantics.

## Control Flow
Compile-time branching on `__i386__` selects the 32-bit versus 64-bit register-frame definition. These structures are then used by ptrace, signal, and low-level introspection interfaces.

## Dependencies
Depends on `linux/compiler.h`, `asm/ptrace-abi.h`, and `asm/processor-flags.h`.

## Integration Points
Provides the concrete register-frame structure that ptrace-aware tools and some UAPI signal or core-dump paths expect on x86.

## Risks
Register ordering and field widths are ABI-critical. Any drift corrupts debugger state interpretation and can impact signal/core-dump tooling.

## Test/Build Signals
Build signal is correct preprocessing for both x86 ABIs. Runtime signal is coherent register display and modification through ptrace.
