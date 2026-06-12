# Research: sources/linux/arch/riscv/include/asm/archrandom.h

## Purpose
This header provides CPU feature discovery and capability plumbing for the RISC-V Linux port, with its visible interface centered on `csr_seed_long`, `arch_get_random_longs`, `arch_get_random_seed_longs`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `csr_seed_long`, `arch_get_random_longs`, `arch_get_random_seed_longs`.
- Notable macros/constants: `ASM_RISCV_ARCHRANDOM_H`, `SEED_RETRY_LOOPS`.

## Control Flow
This file exposes behavior through helpers such as `csr_seed_long`, `arch_get_random_longs`, `arch_get_random_seed_longs`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  ASM_RISCV_ARCHRANDOM_H.

## Dependencies
- Direct includes: `asm/csr.h`, `asm/processor.h`.

## Integration Points
Integration happens through callers of `csr_seed_long`, `arch_get_random_longs`, `arch_get_random_seed_longs`; neighbor headers such as `asm/csr.h`, `asm/processor.h`. In practice this places the file inside the RISC-V CPU feature discovery and capability plumbing layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `csr_seed_long`, `arch_get_random_longs`, `arch_get_random_seed_longs`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
