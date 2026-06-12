# Research: sources/linux/arch/riscv/include/asm/cpuidle.h

## Purpose
This header provides CPU control and execution context for the RISC-V Linux port, with its visible interface centered on `cpu_do_idle`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `cpu_do_idle`.
- Notable macros/constants: `_ASM_RISCV_CPUIDLE_H`.

## Control Flow
This file exposes behavior through helpers such as `cpu_do_idle`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_CPUIDLE_H.

## Dependencies
- Direct includes: `asm/barrier.h`, `asm/processor.h`.

## Integration Points
Integration happens through callers of `cpu_do_idle`; neighbor headers such as `asm/barrier.h`, `asm/processor.h`. In practice this places the file inside the RISC-V CPU control and execution context layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `cpu_do_idle`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
