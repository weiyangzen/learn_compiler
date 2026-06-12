# Research: sources/linux/arch/riscv/include/asm/dma-noncoherent.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `riscv_noncoherent_register_cache_ops`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `riscv_noncoherent_register_cache_ops`.
- Important data shapes include structs `struct riscv_nonstd_cache_ops`.
- Notable macros/constants: `__ASM_DMA_NONCOHERENT_H`.

## Control Flow
This file exposes behavior through helpers such as `riscv_noncoherent_register_cache_ops`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __ASM_DMA_NONCOHERENT_H.

## Dependencies
- Direct includes: `linux/dma-direct.h`.

## Integration Points
Integration happens through callers of `riscv_noncoherent_register_cache_ops`; neighbor headers such as `linux/dma-direct.h`; type contracts like `struct riscv_nonstd_cache_ops`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `riscv_noncoherent_register_cache_ops`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
