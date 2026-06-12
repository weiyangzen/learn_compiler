# Research: sources/linux/arch/arm/include/asm/irqflags.h

## Purpose
CPU interrupt mask handling.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `arch_local_irq_save`, `volatile`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_IRQFLAGS_H`, `IRQMASK_REG_NAME_R`, `IRQMASK_REG_NAME_W`, `IRQMASK_I_BIT`, `arch_local_irq_save`, `arch_local_irq_enable`, `arch_local_irq_disable`, `local_fiq_enable`, and 6 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_CPU_V7M`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `arch_local_irq_save`, `volatile` mostly compute simple values inline or forward work to out-of-line implementations.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- Direct includes are `asm/ptrace.h`, `asm-generic/irqflags.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_CPU_V7M`.

## Integration Points
- Integration is in privileged control paths such as exceptions, interrupts, tracing, debugging, or virtualization handoff.
- Key integration hooks visible in this file are `arch_local_irq_save`, `volatile`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_ARM_IRQFLAGS_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
