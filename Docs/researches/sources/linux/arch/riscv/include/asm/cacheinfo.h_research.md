# Research: sources/linux/arch/riscv/include/asm/cacheinfo.h

## Purpose
This header provides memory-management support for the RISC-V Linux port, with its visible interface centered on `riscv_set_cacheinfo_ops`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `riscv_set_cacheinfo_ops`.
- Important data shapes include structs `struct riscv_cacheinfo_ops`, `struct attribute_group`, `struct cacheinfo` and enums `enum cache_type`.
- Notable macros/constants: `_ASM_RISCV_CACHEINFO_H`.

## Control Flow
This file exposes behavior through helpers such as `riscv_set_cacheinfo_ops`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_CACHEINFO_H.

## Dependencies
- Direct includes: `linux/cacheinfo.h`.

## Integration Points
Integration happens through callers of `riscv_set_cacheinfo_ops`; neighbor headers such as `linux/cacheinfo.h`; type contracts like `struct riscv_cacheinfo_ops`, `struct attribute_group`, `struct cacheinfo`. In practice this places the file inside the RISC-V memory-management support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `riscv_set_cacheinfo_ops`.
- Runtime signal: driver bring-up, cache-maintenance behavior, and ordering-sensitive I/O accesses are where regressions usually surface.
