# Research: sources/linux/arch/arm/kernel/fiq.c

## Purpose
Implements the ARM FIQ ownership stack, vector installation, and basic enable/disable helpers for fast interrupt handlers.

## Important APIs/Data Structures
Exports `set_fiq_handler`, `claim_fiq`, `release_fiq`, `enable_fiq`, `disable_fiq`, and `init_FIQ`. Tracks `current_fiq`, `default_owner`, saved default instruction/register state, and uses `struct fiq_handler` plus `struct pt_regs`.

## Control Flow
`claim_fiq()` asks the current owner to relinquish control if possible, then chains the new owner on top. `release_fiq()` requires LIFO release and walks back to a prior owner, repeatedly calling its reacquire callback until success. `set_fiq_handler()` copies code into the FIQ vector slot and flushes I-cache as needed. `init_FIQ()` snapshots the default vector and register state.

## Dependencies
Depends on FIQ register helpers from `fiqasm.S`, vector-page mapping via `vectors_page`, cache flush helpers, and generic IRQ enable/disable APIs.

## Integration Points
Provides the common architecture service that platform or driver FIQ users consume to install and swap fast interrupt handlers without each user rewriting vector management.

## Risks
FIQ code runs in a highly privileged, timing-sensitive path. Ownership protocol violations, bad vector copies, or cache-flush mistakes can wedge interrupt handling or crash the system.

## Test/Build Signals
`show_fiq_list()` contributes observability to interrupt reporting. Correct FIQ nesting, handler replacement, and vector execution are the relevant runtime signals.
