# Research: sources/linux/arch/mips/dec/kn01-berr.c

## Purpose
- Handles parity-error and timeout bus events for KN01/DS2100/3100-class systems that lack the later ECC logic.

## Important APIs and Data Structures
- Exported handlers are `dec_kn01_be_handler()`, `dec_kn01_be_interrupt()`, and `dec_kn01_be_init()`.
- `cached_kn01_csr` preserves writable control bits for the KN01 CSR and is protected by `kn01_lock`.
- `dec_kn01_be_backend()` reconstructs the physical address involved in the fault, including TLB probing for mapped accesses.

## Control Flow
- Initialization caches CSR writable bits, enables parity detection, and clears any leftover bus error.
- On a bus error, the backend acknowledges the hardware first, determines whether the event came from instruction/data access or asynchronous interrupt context, reconstructs the address, classifies it as memory parity or I/O timeout, and chooses fatal versus fixup action.
- Interrupt context verifies the CSR really reports memory error before escalating.

## Dependencies
- Depends on KN01 CSR/error registers, MIPS TLB probing instructions, user-access helpers for fetching the faulting instruction, and trap infrastructure.

## Integration Points
- Registered by `dec/setup.c` as both exception handler and interrupt handler for KN01-like systems.

## Risks
- The address reconstruction path is architecture-specific and fragile, especially for mapped accesses and branch-delay exceptions.
- Acknowledge-before-analysis is intentional but means postmortem hardware state is short-lived.

## Test/Build Signals
- Signals include successful parity-enable initialization and correct differentiation between true memory parity faults and unrelated bus/video events.
