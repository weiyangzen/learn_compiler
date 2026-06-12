# Research: sources/linux/arch/xtensa/include/asm/kasan.h

## Purpose
Defines Xtensa KASAN shadow layout helpers.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `kasan_early_init`, `kasan_init`.
- Important macros/constants include `__ASM_KASAN_H`, `KASAN_SHADOW_SCALE_SHIFT`, `KASAN_START_VADDR`, `KASAN_SHADOW_START`, `KASAN_SHADOW_SIZE`, `KASAN_SHADOW_END`, `KASAN_SHADOW_OFFSET`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.
- The implementation also relies on macro-style helpers such as `KASAN_SHADOW_START`, `KASAN_SHADOW_SIZE`, `KASAN_SHADOW_END`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `linux/kernel.h`, `linux/sizes.h`, `asm/kmem_layout.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_KASAN`, `CONFIG_KASAN_SHADOW_OFFSET`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/kernel.h`, `linux/sizes.h`, `asm/kmem_layout.h`.
- Compile-time behavior is steered by local macros such as `__ASM_KASAN_H`, `KASAN_SHADOW_SCALE_SHIFT`, `KASAN_START_VADDR`, `KASAN_SHADOW_START`, `KASAN_SHADOW_SIZE`.
- Configuration sensitivity is visible through `CONFIG_KASAN`, `CONFIG_KASAN_SHADOW_OFFSET`.
