# Research: sources/linux/arch/arm/mach-exynos/headsmp.S

## Purpose
This assembly file implements low-level routines such as `exynos4_secondary_startup` for CPU bring-up, suspend/resume, or firmware handoff.

## Important APIs/Data Structures
Primary routines: `ENTRY`, `ARM_BE8`, `ENDPROC`.
Assembly entry points: `exynos4_secondary_startup`.

## Control Flow
Control flow is entry-point driven: execution reaches `exynos4_secondary_startup` from early boot, secondary CPU release, or suspend/resume trampolines, performs register-level setup, and then returns to higher-level ARM code.

## Dependencies
Direct code dependencies: `linux/linkage.h`, `linux/init.h`, `asm/assembler.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-exynos` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `ENTRY`, `ARM_BE8`, `ENDPROC` when those symbols are referenced from other files or callback tables.
Assembly entry points connect directly to generic ARM boot or suspend trampolines.

## Risks
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.

## Test/Build Signals
Runtime signal: SMP validation requires booting with multiple CPUs online and, where applicable, exercising CPU hotplug paths.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
