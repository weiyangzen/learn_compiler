# Research: sources/linux/arch/arm/mach-exynos/Kconfig

## Purpose
This Kconfig file defines architecture-specific configuration entries for `mach-exynos`, exposing `ARCH_EXYNOS`, `S5P_DEV_MFC`, `ARCH_EXYNOS3`, `ARCH_EXYNOS4`, `ARCH_EXYNOS5`, `SOC_EXYNOS3250`, and 10 more. and related dependency gates to the ARM build.

## Important APIs/Data Structures
Key symbols: `ARCH_EXYNOS`, `S5P_DEV_MFC`, `ARCH_EXYNOS3`, `ARCH_EXYNOS4`, `ARCH_EXYNOS5`, `SOC_EXYNOS3250`, `CPU_EXYNOS4210`, `SOC_EXYNOS4212`, `SOC_EXYNOS4412`, `SOC_EXYNOS5250`, and 6 more..
The substantive data structure is the symbol/dependency graph created by `config`, `depends on`, `select`, and `default` statements.

## Control Flow
Kconfig control flow is declarative: the parser reads `ARCH_EXYNOS`, `S5P_DEV_MFC`, `ARCH_EXYNOS3`, `ARCH_EXYNOS4`, `ARCH_EXYNOS5`, `SOC_EXYNOS3250`, and 10 more., evaluates visibility and dependency expressions, and propagates the resulting symbols into later build stages.

## Dependencies
Configuration dependencies are encoded directly in symbol relationships inside the file; those relationships are the primary external contract.

## Integration Points
Its integration point is Kconfig symbol export, which downstream Makefiles and sources test through `ARCH_EXYNOS`, `S5P_DEV_MFC`, `ARCH_EXYNOS3`, `ARCH_EXYNOS4`, `ARCH_EXYNOS5`, `SOC_EXYNOS3250`, and 10 more..

## Risks
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Symbol dependency mistakes can silently overbuild or underbuild platform support, producing configurations that compile but do not boot.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Build signal: this file affects `menuconfig`/`oldconfig` symbol resolution through `ARCH_EXYNOS`, `S5P_DEV_MFC`, `ARCH_EXYNOS3`, `ARCH_EXYNOS4`, `ARCH_EXYNOS5`, `SOC_EXYNOS3250`, `CPU_EXYNOS4210`, `SOC_EXYNOS4212`, `SOC_EXYNOS4412`, `SOC_EXYNOS5250`, and 6 more..
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
