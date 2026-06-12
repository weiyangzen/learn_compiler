# Research: sources/linux/arch/openrisc/kernel/vmlinux.lds.S

## Purpose
OpenRISC linker script that lays out kernel text, data, init sections, per-CPU areas, and architecture-specific alignment constraints.

## Important APIs/Data Structures
- macros/constants: `LOAD_OFFSET`, `LOAD_BASE`, `__OUTPUT_FORMAT`

## Control Flow
The linker script is declarative: the linker processes its section order, alignment, and symbol assignments to produce the final kernel image layout.

## Dependencies
- Direct includes: `asm/page.h`, `asm/cache.h`, `asm/thread_info.h`, `asm-generic/vmlinux.lds.h`

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
The main build signal is successful assembly plus boot/runtime exercise of the relevant path, since most defects surface only when the generated image executes on hardware or emulation.
