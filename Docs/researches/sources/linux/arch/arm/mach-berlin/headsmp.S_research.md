# Research: sources/linux/arch/arm/mach-berlin/headsmp.S

## Purpose
This assembly file carries low-level `mach-berlin` machine support that must run below normal C runtime assumptions.

## Important APIs/Data Structures
This file is mostly declarative and exposes its interface through compile-time constants and inclusion into neighboring machine files.

## Control Flow
Control flow is entry-point driven: execution reaches the assembly entry stubs from early boot, secondary CPU release, or suspend/resume trampolines, performs register-level setup, and then returns to higher-level ARM code.

## Dependencies
Direct code dependencies: `linux/linkage.h`, `linux/init.h`, `asm/assembler.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-berlin` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.

## Test/Build Signals
Runtime signal: SMP validation requires booting with multiple CPUs online and, where applicable, exercising CPU hotplug paths.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
