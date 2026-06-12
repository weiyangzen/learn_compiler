# Research: sources/linux/arch/sh/kernel/head_32.S

## Purpose
Primary 32-bit SH bootstrap assembly. It provides the earliest execution path, initial memory-management setup, and the shared stack_start structure used for both boot and secondary CPU startup.

## Important APIs/Data Structures
- Key entry labels: `boot_params_page`, `_stext`, `stack_start`

## Control Flow
Execution begins at _stext, establishes a temporary environment, sanitizes or rebuilds PMB/MMU state, and eventually reaches the C boot path. The file also emits boot_params_page and stack_start data that later code, including generic SMP bring-up, fills in before jumping secondaries into the common early path.

## Dependencies
- Included headers indicate dependencies on `linux/init.h`, `linux/linkage.h`, `asm/thread_info.h`, `asm/mmu.h`, `cpu/mmu_context.h`.

## Integration Points
Supplies the _stext entry used by platform SMP code when starting a secondary CPU and the stack_start structure consumed by smp.c. It also defines the raw boot contract with firmware/boot loaders before setup.c takes over.

## Risks
This code runs before most debugging or memory services exist. Any regression in address mode assumptions, MMU setup, or stack_start layout can produce hard hangs with almost no visibility.

## Test/Build Signals
- Build signals are correct assembly of _stext, boot_params_page, and stack_start. Runtime signals are successful cold boot and secondary CPU entry into start_secondary() when SMP is enabled.
- Assembly-specific signal: the named ENTRY labels must assemble and link at the expected addresses.
