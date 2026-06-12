# Research: sources/linux/arch/arm/mach-rpc/Kconfig

## Purpose
Defines the legacy ARM RiscPC machine option and encodes the narrow toolchain and platform constraints required to build it.

## Important APIs/Data Structures
- `config ARCH_RPC` is the only symbol.
- It depends on old ARMv4 MMU+ATAGS configurations, little-endian mode, and specific GCC constraints.
- It selects Acorn-specific infrastructure such as `ARCH_ACORN`, `FIQ`, `ISA_DMA_API`, `LEGACY_TIMER_TICK`, `NEED_MACH_IO_H`, and `NEED_MACH_MEMORY_H`.

## Control Flow
Purely declarative. Enabling `ARCH_RPC` makes the Acorn/RiscPC machine code visible and pulls in the platform facilities its C and assembly files assume.

## Dependencies
Depends on a very narrow legacy ARM configuration space and explicitly excludes several other ARM machine families and Clang.

## Integration Points
Controls whether `mach-rpc/Makefile` contributes the DMA, ecard, IRQ, timer, and machine files analyzed here.

## Risks
The strict compiler/version gating shows this platform is fragile. If the constraints are loosened without auditing the codegen-sensitive assembly and MMU assumptions, the machine may build but fail at runtime.

## Test/Build Signals
Signals are successful visibility of `ARCH_RPC` only in matching legacy configurations and correct compilation of the full `mach-rpc` object list.
