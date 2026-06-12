# Research: sources/linux/arch/powerpc/sysdev/fsl_gtm.c

## Purpose
Implements the Freescale General-purpose Timers Module API, allowing clients to reserve 16-bit timers, configure one-shot or periodic timing, stop/ack timers, and initialize GTM instances from device tree.

## Important APIs/Data Structures
`struct gtm` holds the timer block clock, MMIO registers, four `struct gtm_timer` instances, and a lock; all instances are linked in `gtms`. Exported APIs are `gtm_get_timer16()`, `gtm_get_specific_timer16()`, `gtm_put_timer16()`, `gtm_set_timer16()`, `gtm_set_exact_timer16()`, `gtm_stop_timer16()`, and `gtm_ack_timer16()`. Internal helpers are `gtm_set_ref_timer16()` and `gtm_set_shortcuts()`.

## Control Flow
`fsl_gtm_init()` scans OF nodes compatible with `fsl,gtm`, allocates a `gtm` object, reads `clock-frequency`, maps four IRQs and register space, wires each `gtm_timer` to its per-timer register shortcuts, stores the object on a global list, and preserves the OF node through `np->data`. Callers later reserve timers from the global list or by specific GTM, then program them through `gtm_set_timer16()` or `gtm_set_exact_timer16()`, which derive prescaler settings and funnel into `gtm_set_ref_timer16()` for the actual stop/reset/program/start sequence. Release stops the timer and clears the requested flag.

## Dependencies
Depends on OF property/IRQ mapping, MMIO helpers, spinlocks, and public GTM types from `asm/fsl_gtm.h`.

## Integration Points
Acts as a shared timer service for Freescale drivers that need a GTM timer and know only the exported API or a GTM node’s `->data` pointer. It integrates with the platform through an `arch_initcall`.

## Risks
Timer allocation is global and first-fit, so consumers can contend unpredictably. Prescaler math assumes the requested interval can be approximated within hardware limits and returns `-EINVAL` otherwise. Storing the allocated `gtm` in `np->data` is convenient but relies on the node lifetime being preserved deliberately.

## Test/Build Signals
Built under `CONFIG_FSL_GTM`. Runtime validation includes successful OF discovery, reserved timers returning valid IRQ numbers, and expected interrupt cadence for programmed intervals. Errors include missing `clock-frequency`, insufficient interrupts, or failed register mapping.
