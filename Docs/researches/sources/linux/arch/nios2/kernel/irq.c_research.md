# Research: sources/linux/arch/nios2/kernel/irq.c

## Purpose
This translation unit implements architecture IRQ initialization and dispatch glue for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `do_IRQ`, `chip_unmask`, `chip_mask`, `irq_map`, `init_IRQ`.
- The file is built around dependencies from `<linux/init.h>`, `<linux/interrupt.h>`, `<linux/irqdomain.h>`, `<linux/of.h>`.

## Control Flow
- The source is organized around `do_IRQ`, `chip_unmask`, `chip_mask`, `irq_map`, `init_IRQ`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<linux/init.h>`, `<linux/interrupt.h>`, `<linux/irqdomain.h>`, `<linux/of.h>`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `do_IRQ`, `chip_unmask`, `chip_mask`, `irq_map`, `init_IRQ` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
