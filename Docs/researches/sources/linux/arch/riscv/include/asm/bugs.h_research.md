# Research: sources/linux/arch/riscv/include/asm/bugs.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `ghostwrite_set_vulnerable`, `ghostwrite_enable_mitigation`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `ghostwrite_set_vulnerable`, `ghostwrite_enable_mitigation`.
- Important data shapes include enums `enum mitigation_state`.
- Notable macros/constants: `__ASM_BUGS_H`.

## Control Flow
This file exposes behavior through helpers such as `ghostwrite_set_vulnerable`, `ghostwrite_enable_mitigation`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __ASM_BUGS_H.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.

## Integration Points
Integration happens through callers of `ghostwrite_set_vulnerable`, `ghostwrite_enable_mitigation`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `ghostwrite_set_vulnerable`, `ghostwrite_enable_mitigation`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
