# Research: sources/linux/arch/riscv/include/asm/delay.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `udelay`, `ndelay`, `__delay`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `udelay`, `ndelay`, `__delay`.
- Notable macros/constants: `_ASM_RISCV_DELAY_H`, `udelay`, `ndelay`.

## Control Flow
This file exposes behavior through helpers such as `udelay`, `ndelay`, `__delay`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_DELAY_H.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.

## Integration Points
Integration happens through callers of `udelay`, `ndelay`, `__delay`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `udelay`, `ndelay`, `__delay`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
