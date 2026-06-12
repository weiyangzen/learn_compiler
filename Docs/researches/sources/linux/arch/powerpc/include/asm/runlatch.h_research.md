# Research: sources/linux/arch/powerpc/include/asm/runlatch.h

## Purpose
PPC64 runlatch control helpers used to explicitly toggle processor run state around idle and low-power transitions. The header comment frames it as We manually hard enable-disable, this is called in the idle loop and we don't want to mess up with soft-disable/enable & interrupt replay.

## Important APIs/Data Structures
Key callable entry points include `Copyright`, `__ppc64_runlatch_off`, `__hard_irq_disable`, `__ppc64_runlatch_on`. Important compile-time constants/macros include `_ASM_POWERPC_RUNLATCH_H`, `ppc64_runlatch_off`, `ppc64_runlatch_on`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `Copyright`, `__ppc64_runlatch_off`, `__hard_irq_disable`, `__ppc64_runlatch_on`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Conditional compilation is visibly shaped by `CONFIG_PPC64`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `Copyright`, `__ppc64_runlatch_off`, `__hard_irq_disable`, `__ppc64_runlatch_on`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC64`. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `Copyright`, `__ppc64_runlatch_off`, `__hard_irq_disable`, `__ppc64_runlatch_on`.
