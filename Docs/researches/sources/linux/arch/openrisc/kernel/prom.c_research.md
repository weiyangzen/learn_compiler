# Research: sources/linux/arch/openrisc/kernel/prom.c

## Purpose
Tiny OpenRISC device-tree bootstrap hook that hands the flattened device tree to the generic early OF parser.

## Important APIs/Data Structures
- functions: `early_init_devtree`

## Control Flow
Early boot passes the firmware-provided flattened device tree into the generic OF bootstrap, after which the rest of device discovery happens elsewhere.

## Dependencies
- Direct includes: `linux/init.h`, `linux/types.h`, `linux/memblock.h`, `linux/of_fdt.h`, `asm/page.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `early_init_devtree`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
