# Research: sources/linux/arch/riscv/include/asm/exec.h

## Purpose
This header provides kernel entry and binary interface support for the RISC-V Linux port, with its visible interface centered on `arch_align_stack`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `arch_align_stack`.
- Notable macros/constants: `__ASM_EXEC_H`.

## Control Flow
This file exposes behavior through helpers such as `arch_align_stack`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __ASM_EXEC_H.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.

## Integration Points
Integration happens through callers of `arch_align_stack`. In practice this places the file inside the RISC-V kernel entry and binary interface support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `arch_align_stack`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
