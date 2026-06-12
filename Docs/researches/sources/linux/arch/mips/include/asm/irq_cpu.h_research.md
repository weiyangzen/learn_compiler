# Research: sources/linux/arch/mips/include/asm/irq_cpu.h

## Purpose
MIPS CPU interrupt definitions. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Key structs include `struct device_node`. Exported entry points include `mips_cpu_irq_init()`, `mips_cpu_irq_of_init()`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `mips_cpu_irq_init()`, `mips_cpu_irq_of_init()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types. Compile-time variation is controlled by `CONFIG_IRQ_DOMAIN`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 20 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
