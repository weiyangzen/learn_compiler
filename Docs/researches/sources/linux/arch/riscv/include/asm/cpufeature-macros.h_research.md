# Research: sources/linux/arch/riscv/include/asm/cpufeature-macros.h

## Purpose
This header provides CPU feature discovery and capability plumbing for the RISC-V Linux port, with its visible interface centered on `__riscv_has_extension_likely`, `__riscv_has_extension_unlikely`, `riscv_has_extension_unlikely`, `riscv_has_extension_likely`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `__riscv_has_extension_likely`, `__riscv_has_extension_unlikely`, `riscv_has_extension_unlikely`, `riscv_has_extension_likely`, `__riscv_isa_extension_available`.
- Notable macros/constants: `_ASM_CPUFEATURE_MACROS_H`, `STANDARD_EXT`, `riscv_isa_extension_available`.

## Control Flow
This file exposes behavior through helpers such as `__riscv_has_extension_likely`, `__riscv_has_extension_unlikely`, `riscv_has_extension_unlikely`, `riscv_has_extension_likely`, `__riscv_isa_extension_available`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_CPUFEATURE_MACROS_H.

## Dependencies
- Direct includes: `asm/hwcap.h`, `asm/alternative-macros.h`.

## Integration Points
Integration happens through callers of `__riscv_has_extension_likely`, `__riscv_has_extension_unlikely`, `riscv_has_extension_unlikely`, `riscv_has_extension_likely`, `__riscv_isa_extension_available`; neighbor headers such as `asm/hwcap.h`, `asm/alternative-macros.h`. In practice this places the file inside the RISC-V CPU feature discovery and capability plumbing layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `__riscv_has_extension_likely`, `__riscv_has_extension_unlikely`, `riscv_has_extension_unlikely`, `riscv_has_extension_likely`, `__riscv_isa_extension_available`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
