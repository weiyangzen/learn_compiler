# Research: sources/linux/arch/riscv/include/asm/cfi.h

## Purpose
This header provides debugging, tracing, and trap support for the RISC-V Linux port, with its visible interface centered on `handle_cfi_failure`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `handle_cfi_failure`.
- Important data shapes include structs `struct pt_regs` and enums `enum bug_trap_type`.
- Notable macros/constants: `_ASM_RISCV_CFI_H`, `__bpfcall`.

## Control Flow
This file exposes behavior through helpers such as `handle_cfi_failure`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_CFI_H, ifdef  CONFIG_CFI.

## Dependencies
- Direct includes: `linux/bug.h`.
- Important build-time gates: `CONFIG_CFI`.

## Integration Points
Integration happens through callers of `handle_cfi_failure`; neighbor headers such as `linux/bug.h`; type contracts like `struct pt_regs`. In practice this places the file inside the RISC-V debugging, tracing, and trap support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_CFI`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `handle_cfi_failure`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
