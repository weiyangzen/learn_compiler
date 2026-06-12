# Research: sources/linux/arch/arm/mach-berlin/Kconfig

## Purpose
This Kconfig file defines architecture-specific configuration entries for `mach-berlin`, exposing `ARCH_BERLIN`, `MACH_BERLIN_BG2`, `MACH_BERLIN_BG2CD`, `MACH_BERLIN_BG2Q` and related dependency gates to the ARM build.

## Important APIs/Data Structures
Key symbols: `ARCH_BERLIN`, `MACH_BERLIN_BG2`, `MACH_BERLIN_BG2CD`, `MACH_BERLIN_BG2Q`.
The substantive data structure is the symbol/dependency graph created by `config`, `depends on`, `select`, and `default` statements.

## Control Flow
Kconfig control flow is declarative: the parser reads `ARCH_BERLIN`, `MACH_BERLIN_BG2`, `MACH_BERLIN_BG2CD`, `MACH_BERLIN_BG2Q`, evaluates visibility and dependency expressions, and propagates the resulting symbols into later build stages.

## Dependencies
Configuration dependencies are encoded directly in symbol relationships inside the file; those relationships are the primary external contract.

## Integration Points
Its integration point is Kconfig symbol export, which downstream Makefiles and sources test through `ARCH_BERLIN`, `MACH_BERLIN_BG2`, `MACH_BERLIN_BG2CD`, `MACH_BERLIN_BG2Q`.

## Risks
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Symbol dependency mistakes can silently overbuild or underbuild platform support, producing configurations that compile but do not boot.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Build signal: this file affects `menuconfig`/`oldconfig` symbol resolution through `ARCH_BERLIN`, `MACH_BERLIN_BG2`, `MACH_BERLIN_BG2CD`, `MACH_BERLIN_BG2Q`.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
