# Research: sources/linux/arch/openrisc/include/asm/irqflags.h

## Purpose
This header provides interrupt-flag save/restore primitives and local IRQ masking helpers for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Important macros and constants include `___ASM_OPENRISC_IRQFLAGS_H`, `ARCH_IRQ_DISABLED`, `ARCH_IRQ_ENABLED`.
- The file is built around dependencies from `<asm/spr_defs.h>`, `<asm-generic/irqflags.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<asm/spr_defs.h>`, `<asm-generic/irqflags.h>`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.
- It contributes low-level ABI or primitive contracts that other OpenRISC sources compile against once the architecture is enabled in `sources/linux/arch/openrisc/Kconfig`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `___ASM_OPENRISC_IRQFLAGS_H`, `ARCH_IRQ_DISABLED`, `ARCH_IRQ_ENABLED` without needing fallback generic definitions.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
