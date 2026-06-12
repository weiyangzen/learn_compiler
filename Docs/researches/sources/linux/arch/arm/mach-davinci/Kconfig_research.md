# Research: sources/linux/arch/arm/mach-davinci/Kconfig

## Purpose
This Kconfig file defines architecture-specific configuration entries for `mach-davinci`, exposing `ARCH_DAVINCI`, `ARCH_DAVINCI_DA850`, `ARCH_DAVINCI_DA8XX`, `DAVINCI_MUX`, `DAVINCI_MUX_DEBUG`, `DAVINCI_MUX_WARNINGS` and related dependency gates to the ARM build.

## Important APIs/Data Structures
Key symbols: `ARCH_DAVINCI`, `ARCH_DAVINCI_DA850`, `ARCH_DAVINCI_DA8XX`, `DAVINCI_MUX`, `DAVINCI_MUX_DEBUG`, `DAVINCI_MUX_WARNINGS`.
The substantive data structure is the symbol/dependency graph created by `config`, `depends on`, `select`, and `default` statements.

## Control Flow
Kconfig control flow is declarative: the parser reads `ARCH_DAVINCI`, `ARCH_DAVINCI_DA850`, `ARCH_DAVINCI_DA8XX`, `DAVINCI_MUX`, `DAVINCI_MUX_DEBUG`, `DAVINCI_MUX_WARNINGS`, evaluates visibility and dependency expressions, and propagates the resulting symbols into later build stages.

## Dependencies
Configuration dependencies are encoded directly in symbol relationships inside the file; those relationships are the primary external contract.

## Integration Points
Its integration point is Kconfig symbol export, which downstream Makefiles and sources test through `ARCH_DAVINCI`, `ARCH_DAVINCI_DA850`, `ARCH_DAVINCI_DA8XX`, `DAVINCI_MUX`, `DAVINCI_MUX_DEBUG`, `DAVINCI_MUX_WARNINGS`.

## Risks
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Symbol dependency mistakes can silently overbuild or underbuild platform support, producing configurations that compile but do not boot.

## Test/Build Signals
Build signal: this file affects `menuconfig`/`oldconfig` symbol resolution through `ARCH_DAVINCI`, `ARCH_DAVINCI_DA850`, `ARCH_DAVINCI_DA8XX`, `DAVINCI_MUX`, `DAVINCI_MUX_DEBUG`, `DAVINCI_MUX_WARNINGS`.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
