# Research: sources/linux/arch/arm/mach-footbridge/Kconfig

## Purpose
This Kconfig file defines architecture-specific configuration entries for `mach-footbridge`, exposing `ARCH_FOOTBRIDGE`, `ARCH_EBSA285_HOST`, `ARCH_NETWINDER`, `FOOTBRIDGE`, `ARCH_EBSA285` and related dependency gates to the ARM build.

## Important APIs/Data Structures
Key symbols: `ARCH_FOOTBRIDGE`, `ARCH_EBSA285_HOST`, `ARCH_NETWINDER`, `FOOTBRIDGE`, `ARCH_EBSA285`.
The substantive data structure is the symbol/dependency graph created by `config`, `depends on`, `select`, and `default` statements.

## Control Flow
Kconfig control flow is declarative: the parser reads `ARCH_FOOTBRIDGE`, `ARCH_EBSA285_HOST`, `ARCH_NETWINDER`, `FOOTBRIDGE`, `ARCH_EBSA285`, evaluates visibility and dependency expressions, and propagates the resulting symbols into later build stages.

## Dependencies
Configuration dependencies are encoded directly in symbol relationships inside the file; those relationships are the primary external contract.

## Integration Points
Its integration point is Kconfig symbol export, which downstream Makefiles and sources test through `ARCH_FOOTBRIDGE`, `ARCH_EBSA285_HOST`, `ARCH_NETWINDER`, `FOOTBRIDGE`, `ARCH_EBSA285`.

## Risks
- Symbol dependency mistakes can silently overbuild or underbuild platform support, producing configurations that compile but do not boot.
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.

## Test/Build Signals
Build signal: this file affects `menuconfig`/`oldconfig` symbol resolution through `ARCH_FOOTBRIDGE`, `ARCH_EBSA285_HOST`, `ARCH_NETWINDER`, `FOOTBRIDGE`, `ARCH_EBSA285`.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
