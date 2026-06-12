# Research: sources/linux/arch/riscv/include/asm/kasan.h

## Purpose
This header provides memory-management support for the RISC-V Linux port, with its visible interface centered on `kasan_init`, `kasan_swapper_init`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kasan_init`, `kasan_swapper_init`.
- Notable macros/constants: `__ASM_KASAN_H`, `KASAN_SHADOW_SCALE_SHIFT`, `KASAN_SHADOW_SIZE`, `KASAN_SHADOW_START`, `KASAN_SHADOW_END`, `KASAN_SHADOW_OFFSET`.

## Control Flow
This file exposes behavior through helpers such as `kasan_init`, `kasan_swapper_init`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __ASM_KASAN_H, ifndef  __ASSEMBLER__, ifdef  CONFIG_KASAN.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.
- Important build-time gates: `CONFIG_KASAN`.

## Integration Points
Integration happens through callers of `kasan_init`, `kasan_swapper_init`. In practice this places the file inside the RISC-V memory-management support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_KASAN`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `kasan_init`, `kasan_swapper_init`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
