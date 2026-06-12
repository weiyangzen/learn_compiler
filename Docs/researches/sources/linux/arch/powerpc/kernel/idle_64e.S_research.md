# Research: sources/linux/arch/powerpc/kernel/idle_64e.S

## Purpose
This file provides 64-bit Book3E idle entry implementations, including a generic wait-loop idle and an ePAPR hypercall-based idle path, while coordinating with the PowerPC soft/hard interrupt masking model.

## Important APIs/data structures
- Macro template: `BOOK3E_IDLE`.
- Exported entry points: `epapr_ev_idle`, `e500_idle`.
- Idle loops: `BOOK3E_IDLE_LOOP`, `EPAPR_EV_IDLE_LOOP`, `idle_loop`, `epapr_ev_idle_start`.
- PACA fields used directly: `PACAIRQHAPPENED`, `PACAIRQSOFTMASK`, `PACACURRENT`.
- Thread flag dependency: `_TLF_NAPPING`.

## Control flow
- Each idle entry saves LR, hard-disables interrupts, and checks whether a soft-disabled interrupt arrived before sleep.
- If work is already pending, it marks `PACA_IRQ_HARD_DIS` and returns immediately.
- Otherwise it marks interrupts soft-enabled in the PACA, optionally traces irq enable for lockdep, sets `_TLF_NAPPING` in the current thread flags so wakeup exceptions can return to the right site, re-enables hard interrupts, and enters either:
  - a `wait` loop (`e500_idle`), or
  - an ePAPR `EV_IDLE` hypercall loop (`epapr_ev_idle`).
- On interrupt wakeup, control returns through the saved LR to the caller.

## Dependencies
- PACA/thread offsets from `asm/asm-offsets.h`.
- Interrupt state constants from `asm/hw_irq.h`.
- ePAPR hypercall token definitions from `asm/epapr_hcalls.h`.
- Trace support under `CONFIG_TRACE_IRQFLAGS`.

## Integration points
- Called from platform idle code as the concrete low-power entry implementation for 64-bit Book3E systems.
- Depends on higher-level wakeup exception code honoring `_TLF_NAPPING`.
- Shares the same PACA irq bookkeeping model as `irq_64.c`.

## Risks
- The file manually manipulates PACA irq state; mismatch with the C-side soft-mask protocol can lose or duplicate interrupts.
- The ePAPR hypercall sequence depends on later patching of the placeholder opcodes.
- The loop-based wait/hypercall model assumes wakeups always unwind via the exception return logic.

## Test/build signals
- Main build-time splits are trace support and ePAPR hypercall usage.
- Runtime validation comes from entering/exiting idle without losing pending interrupts on 64-bit Book3E hardware.
- No local self-tests are present.
