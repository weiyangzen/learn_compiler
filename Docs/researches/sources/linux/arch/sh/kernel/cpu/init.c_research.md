# Research: sources/linux/arch/sh/kernel/cpu/init.c

## Purpose
Performs early SH CPU bring-up: probing the CPU subtype, sizing caches, initializing cache/FPU/DSP state, computing cache-shape auxvec data, and finishing boot-CPU architectural setup.

## Important APIs/Data Structures
- Function `speculative_execution_init()`.
- Function `expmask_init()`.
- Function `fpu_init()`.
- Function `release_dsp()`.
- Function `dsp_init()`.

## Control Flow
The boot CPU path probes the processor, derives cache geometry fields, conditionally purges and reprograms caches, records cache-shape auxvec values, disables or probes FPU and DSP support, seeds the ASID cache, and then finishes boot-CPU-only trap and extended-state setup.

## Dependencies
- Includes <linux/init.h>
- Includes <linux/kernel.h>
- Includes <linux/mm.h>
- Includes <linux/log2.h>
- Includes <asm/mmu_context.h>
- Includes <asm/processor.h>
- Includes <linux/uaccess.h>
- Includes <asm/page.h>

## Integration Points
- Integrated from the SH architecture boot, trap, or device-registration path.

## Risks
The code touches caches, ASIDs, privilege-sensitive CPU registers, and optional coprocessors before most recovery paths exist. Errors are often catastrophic and board-specific.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
