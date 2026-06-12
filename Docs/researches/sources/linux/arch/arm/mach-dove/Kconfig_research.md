# Research: sources/linux/arch/arm/mach-dove/Kconfig

## Purpose
This Kconfig file defines architecture-specific configuration entries for `mach-dove`, exposing `ARCH_DOVE`, `DOVE_LEGACY`, `MACH_CM_A510` and related dependency gates to the ARM build.

## Important APIs/Data Structures
Key symbols: `ARCH_DOVE`, `DOVE_LEGACY`, `MACH_CM_A510`.
The substantive data structure is the symbol/dependency graph created by `config`, `depends on`, `select`, and `default` statements.

## Control Flow
Kconfig control flow is declarative: the parser reads `ARCH_DOVE`, `DOVE_LEGACY`, `MACH_CM_A510`, evaluates visibility and dependency expressions, and propagates the resulting symbols into later build stages.

## Dependencies
Configuration dependencies are encoded directly in symbol relationships inside the file; those relationships are the primary external contract.

## Integration Points
Its integration point is Kconfig symbol export, which downstream Makefiles and sources test through `ARCH_DOVE`, `DOVE_LEGACY`, `MACH_CM_A510`.

## Risks
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Symbol dependency mistakes can silently overbuild or underbuild platform support, producing configurations that compile but do not boot.
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.

## Test/Build Signals
Build signal: this file affects `menuconfig`/`oldconfig` symbol resolution through `ARCH_DOVE`, `DOVE_LEGACY`, `MACH_CM_A510`.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
