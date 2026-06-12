# Research: sources/linux/arch/arm/mach-bcm/platsmp.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-bcm` sources.

## Important APIs/Data Structures
This file is mostly declarative and exposes its interface through compile-time constants and inclusion into neighboring machine files.

## Control Flow
The main path prepares shared CPU state, writes a boot vector or power-control registers, issues a wake/reset event, and waits for a secondary core handshake. Hotplug paths mirror this with cache flushes, WFI, and power-state polling.

## Dependencies
The file also depends on generic ARM machine infrastructure and sibling `mach-bcm` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.

## Test/Build Signals
Runtime signal: SMP validation requires booting with multiple CPUs online and, where applicable, exercising CPU hotplug paths.
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
