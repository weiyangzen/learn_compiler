# Research: sources/linux/arch/riscv/include/asm/mmio.h

## Purpose
This header provides MMIO and low-level device access for the RISC-V Linux port, with its visible interface centered on `__raw_writeb`, `__raw_writew`, `__raw_writel`, `__raw_writeq`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `__raw_writeb`, `__raw_writew`, `__raw_writel`, `__raw_writeq`, `__raw_readb`, `__raw_readw`, `__raw_readl`, `__raw_readq`.
- Notable macros/constants: `_ASM_RISCV_MMIO_H`, `__raw_writeb`, `__raw_writew`, `__raw_writel`, `__raw_writeq`, `__raw_readb`, `__raw_readw`, `__raw_readl`, `__raw_readq`, `readb_cpu`, `readw_cpu`, `readl_cpu`.

## Control Flow
This file exposes behavior through helpers such as `__raw_writeb`, `__raw_writew`, `__raw_writel`, `__raw_writeq`, `__raw_readb`, `__raw_readw`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_MMIO_H, ifdef  CONFIG_64BIT, ifdef  CONFIG_64BIT, ifdef  CONFIG_64BIT, ifdef  CONFIG_64BIT, ifdef  CONFIG_64BIT.

## Dependencies
- Direct includes: `linux/types.h`, `asm/fence.h`, `asm/mmiowb.h`.
- Important build-time gates: `CONFIG_64BIT`.

## Integration Points
Integration happens through callers of `__raw_writeb`, `__raw_writew`, `__raw_writel`, `__raw_writeq`, `__raw_readb`; neighbor headers such as `linux/types.h`, `asm/fence.h`, `asm/mmiowb.h`. In practice this places the file inside the RISC-V MMIO and low-level device access layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_64BIT`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `__raw_writeb`, `__raw_writew`, `__raw_writel`, `__raw_writeq`, `__raw_readb`, `__raw_readw`.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Runtime signal: driver bring-up, cache-maintenance behavior, and ordering-sensitive I/O accesses are where regressions usually surface.
