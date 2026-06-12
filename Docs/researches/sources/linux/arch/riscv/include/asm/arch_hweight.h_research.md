# Research: sources/linux/arch/riscv/include/asm/arch_hweight.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `__arch_hweight32`, `__arch_hweight16`, `__arch_hweight8`, `__arch_hweight64`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `__arch_hweight32`, `__arch_hweight16`, `__arch_hweight8`, `__arch_hweight64`.
- Notable macros/constants: `_ASM_RISCV_HWEIGHT_H`, `CPOPW`.

## Control Flow
This file exposes behavior through helpers such as `__arch_hweight32`, `__arch_hweight16`, `__arch_hweight8`, `__arch_hweight64`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_HWEIGHT_H, if  (BITS_PER_LONG == 64), elif  (BITS_PER_LONG == 32), if  BITS_PER_LONG == 64.

## Dependencies
- Direct includes: `asm/alternative-macros.h`, `asm/hwcap.h`.

## Integration Points
Integration happens through callers of `__arch_hweight32`, `__arch_hweight16`, `__arch_hweight8`, `__arch_hweight64`; neighbor headers such as `asm/alternative-macros.h`, `asm/hwcap.h`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `__arch_hweight32`, `__arch_hweight16`, `__arch_hweight8`, `__arch_hweight64`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
